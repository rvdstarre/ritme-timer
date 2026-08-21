# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Ritme Timer ("Voedings- en drinkritme herinneringsapp") is a Dutch personal-health reminder app for meal and water timing. The user sets a start time; the app computes a schedule of water/food reminders and adapts it dynamically when the user confirms a moment later than planned. Code, comments, commit messages, and the changelog are in Dutch — match that when editing existing files.

Single codebase, three targets from one Vue 3 renderer:
- **Electron desktop** (Windows/macOS/Linux) — primary target, system tray, native notifications, auto-update.
- **Capacitor Android/iOS** — same UI, wrapped as a mobile app.
- A `services/api.js` abstraction layer (`src/renderer/src/services/api.js`) branches on `window.electronAPI` to pick the Electron IPC path or the Capacitor (`Preferences` + `LocalNotifications`) path. Any renderer feature that touches storage or notifications must go through this layer, not call Electron or Capacitor APIs directly.

## Commands

```bash
npm run dev          # electron-vite dev — hot-reload desktop app
npm run build         # electron-vite build (main + preload + renderer)
npm run build:web     # build + copies out/renderer -> dist-web/ (Capacitor web assets)
npm run preview       # electron-vite preview
npm run package       # electron-vite build + electron-builder (installer for current OS)
npx cap sync android   # sync dist-web/ into the Android native project (after build:web)
npx cap sync ios       # same, iOS (iOS project isn't checked in — added on demand in CI)
```

There is no lint, typecheck, or test setup/script in this repo (no `test`/`lint` entries in `package.json`, no test files). Don't invent one unless asked.

### Release process

Releases are cut with `release.ps1` (PowerShell — Windows dev machine), not by hand:
1. Bumps `package.json` version (patch by default, or `-Version` override) and moves `CHANGELOG.md`'s `[Unreleased]` section into a new dated version section.
2. Builds the web bundle, syncs Capacitor Android, builds the Android APK and the Windows installer locally.
3. Commits `package.json` + `CHANGELOG.md`, tags `vX.Y.Z`, pushes to `master`.
4. Publishes the Windows `.exe` and Android `.apk` as a GitHub Release on the separate **`rvdstarre/ritme-timer-releases`** repo (not this repo) — pushing the tag here also triggers `.github/workflows/release.yml`, which builds Linux (AppImage/deb/rpm), macOS (dmg), and iOS (ipa) and uploads them to the same releases repo.

When editing `CHANGELOG.md`, keep entries under the `[Unreleased]` heading's `### Toegevoegd` / `### Gewijzigd` / `### Opgelost` / `### Verwijderd` subsections (Keep a Changelog format, Dutch labels) — `release.ps1` depends on that exact structure via regex when cutting a release. Platform-specific entries get a `**Windows:**`/`**macOS:**`/`**Linux:**`/`**Android:**`/`**iOS:**` prefix; no prefix means all platforms.

The app checks for updates against the `rvdstarre/ritme-timer-releases` repo, not this one (see `src/main/update-manager.js`).

## Architecture

### Schema engine (the core logic)

The scheduling rules live in **two parity copies** that must be kept in sync:
- `src/main/schema-engine.js` — used by the Electron main process.
- `src/renderer/src/utils/schema-engine-web.js` — used by the Capacitor (non-Electron) path in the renderer.

They are intentionally duplicated (not shared via import) because one runs in the Electron main process and the other in the renderer/webview. **Any change to scheduling rules must be applied to both files identically.**

Rules encoded in `buildSchedule`:
- Always starts with water, then food.
- Water reminder 30 min before and 30 min after each meal (`WATER_OFFSET_MS`).
- Meals are spaced 2.5 hours apart (`MEAL_INTERVAL_MS`); minimum 6 meals/day (`MIN_MEALS`), labeled Ontbijt/Tussendoor/Lunch/Tussendoor/Avondeten/Tussendoor.
- Moments of the same type within 15 minutes of each other are deduplicated (`deduplicateMoments`).

`confirmMoment(schedule, confirmedId, confirmedAt)` is the dynamic-recalculation entry point: it marks one moment done and shifts every *pending* moment after it by the delta between scheduled and actual confirmation time. `markMissed` flags still-pending moments more than 5 minutes in the past as `missed`. `getNextPending` finds the next upcoming pending moment. Each moment has shape `{ id, type: 'water'|'food', label, scheduledAt, confirmedAt, status: 'pending'|'done'|'missed' }`.

### Electron main process (`src/main/`)

- `index.js` — window/tray/app lifecycle. Window `close` is intercepted to hide (not quit) so the app keeps running in the tray/dock for background notifications; only the tray "Afsluiten" menu item or macOS Cmd+Q actually quits (`app.isQuitting`). Tray creation is wrapped in try/catch because some Linux desktops don't support a system tray.
- `ipc-handlers.js` — all `ipcMain.handle` endpoints (`get-day`, `set-start-time`, `confirm-moment`, `sync-day`, `get-date-keys`). Each mutation persists via `store.js` and, when it affects today, re-schedules notifications via `notification-manager.js` and pushes a `notification-clicked` event back to the renderer.
- `notification-manager.js` — schedules native `Notification`s with `setTimeout` per moment (keyed by moment id in an in-memory `Map`); `scheduleAll` cancels and re-schedules everything, called after every schedule mutation.
- `store.js` — thin wrapper over `electron-store`, keyed by `days: { [dateKey]: { startTime, schedule } }` where `dateKey` is `YYYY-MM-DD`.
- `update-manager.js` — two update paths depending on platform/packaging: `electron-updater` autoUpdater for Windows/macOS/AppImage (auto-downloads, waits for user to install), and a manual GitHub Releases API poll (`checkLinuxManual`) for `.deb`/`.rpm` Linux builds where `electron-updater` can't self-update. Fetches changelog text from the GitHub release body first, falling back to parsing the bundled `CHANGELOG.md`.

`src/preload/index.js` exposes the `window.electronAPI` surface via `contextBridge` (context isolation is on, node integration is off) — this is the only bridge between renderer and main; extend it here when adding new IPC calls.

### Renderer (`src/renderer/src/`)

Vue 3 + Vite + Tailwind, single-page (no router usage currently despite `vue-router` being a dependency). `App.vue` holds the two tabs (`overzicht` for today, plus a second tab) and drives everything through `services/api.js` rather than platform APIs directly — when adding a feature that needs persistence or notifications, add the Electron branch (calling `window.electronAPI.*`) and the Capacitor branch (using `Preferences`/`LocalNotifications` or the local `schema-engine-web.js`) side by side in that file.

Accessibility conventions already in place in `App.vue` worth following for new UI: skip-link to `#hoofdinhoud`, `role="tablist"`/`role="tab"` with arrow-key navigation and roving `tabindex`, an `aria-live="polite"` region for schema updates, and visible `focus-visible` rings on interactive elements.

Notification channels on Android are versioned (`ritme-v2`, `ritme-kritiek-v2` for critical/DND-bypassing alerts) — bump the suffix when changing channel config, since Android caches channel settings per id and won't pick up changes otherwise.
