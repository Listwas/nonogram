# Developing Nonogram

## Project layout

| Location          | Purpose                                                       |
| ----------------- | ------------------------------------------------------------- |
| `src/core/`       | Game rules, validation, sessions, statistics, and persistence |
| `src/App.tsx`     | Screens, dialogs, and session orchestration                   |
| `src/components/` | Board, controls, tutorial, settings, and dialogs              |
| `src/audio.ts`    | Synthesized effects, voice limits, mute, and idle suspension  |
| `src/offline.tsx` | Offline readiness and update flow                             |
| `public/`         | Install metadata, icons, and static assets                    |
| `tools/`          | Build, generation audits, and release verification            |
| `tests/`          | Unit and headless browser suites                              |

`src/core/puzzle.ts` contains clue construction, line deductions, generation, and the public-clue solver. `src/core/session.ts` owns answers, lives, and completion. `src/generator.worker.ts` runs generation away from the interface; checked reserve puzzles provide a bounded fallback.

Game rules are independent of React. Keep public-clue verification separate from intended answers, and preserve saved game and statistics compatibility when changing the model.

## Checks

Install dependencies with `npm ci`. Run `npm test`, then `npm run build` before browser suites, which serve the built `dist/` directory. Each browser suite starts its own local server and closes it and the browser afterward. No display is required.

```sh
npm test
npm run build
npx playwright install chromium webkit
CHROMIUM_PATH="" npm run test:browser
BROWSER=webkit npm run test:browser
```

Browser tests default to `/usr/bin/chromium`; `CHROMIUM_PATH=""` selects Playwright's downloaded Chromium. `BROWSER=webkit` selects WebKit. On supported Linux distributions, `npx playwright install --with-deps chromium webkit` also installs system libraries.

| Command                       | Checks                                                             |
| ----------------------------- | ------------------------------------------------------------------ |
| `npm test`                    | Core rules, saves, generation, and audio lifecycle units           |
| `npm run test:browser`        | Actual gameplay, persistence, input, and effects                   |
| `npm run test:layout`         | Phone, tablet, and desktop layout in both themes                   |
| `npm run test:popups`         | Compact dialogs and no-scroll fit                                  |
| `npm run test:feedback`       | Tutorial interactions and feedback styling                         |
| `npm run test:start`          | Start cues, Continue, restart, and mute behavior                   |
| `npm run test:runtime`        | Audio activation and actual effect output                          |
| `npm run test:battery`        | Idle frames, sleeping audio, paused clocks, and background cleanup |
| `npm run test:fullscreen`     | Mobile control, API handling, and install guidance                 |
| `npm run test:release`        | Bounded failure diagnostics for mismatched release bytes           |
| `node tests/edge-browser.mjs` | Save recovery, generation fallback, and edge cases                 |
| `npm run test:discard`        | Continue/discard flow and saved attempt handling                   |
| `npm run audit`               | Generation audit with an independent Python solver                 |

The generation audit requires Python 3 and is a longer-running check.

Run relevant browser suites in both Chromium and WebKit. The workflow in [`.github/workflows/check.yml`](../.github/workflows/check.yml) defines CI checks. WebKit automation covers browser behavior, not exact physical iPhone audio latency, battery use, or status-bar behavior.

Run heavy suites sequentially, especially on a machine used for other tasks. They do not need to run in parallel to provide coverage. Layout checks may create ignored captures under `docs/previews/`. Raw workstation logs under `docs/validation/` are local artifacts; the checked-in [verification record](VERIFICATION.md) summarizes results and known limits.

## Saves, performance, and updates

Generation runs in a Web Worker and stops when the app goes into the background. Board geometry is reused during a stroke. Rendering follows input; the game does not run a continuous frame loop.

Sound effects use short synthesized buffers with bounded voices and no playback queue. Audio sleeps after the last effect; hidden apps stop effects and active generation. Saves are coalesced after a paint opportunity and flushed on lifecycle transitions. These measures reduce unnecessary work; physical-device battery life has not been measured.

The app keeps its active game, preferences, and statistics in IndexedDB, with a backup record. Inputs update state immediately. Snapshot cloning and writes are deferred beyond the input handler, with an immediate flush for pause/background/update transitions. Preserve the database name and manifest identity so an upgrade keeps existing saves and the same installed app.

Rendering is driven by input and state changes. Clocks update once a second while playing. Do not add a perpetual animation loop for static screens. The browser controls display refresh; there is no app-wide hardware frame-rate cap. Sound effects have short freshness deadlines and bounded voices; stale sounds are dropped rather than queued.

`npm run build` creates `dist/` and a service worker tied to the built asset bytes. Test the production build when changing worker, caching, or update behavior. Updates save before activation and reload, and must keep offline continuation working.

## Deploy

The existing public origin is **https://nonogram-game.pages.dev/**. CI validates source; it does not deploy.

With an authorized local Cloudflare Wrangler login:

```sh
npm run build
# Run the relevant checks above before publishing.
npm run deploy
node tools/verify-live.mjs
BROWSER=webkit node tools/verify-live.mjs
```

`npm run deploy` rebuilds and publishes to the existing Cloudflare Pages project `nonogram-game`. The live verifier compares deployed files with local `dist/` bytes, then exercises input, save/reload, and offline continuation. It writes `docs/live-chromium.json` or `docs/live-webkit.json` as a release snapshot. It needs curl in addition to the browser dependencies. Keep these snapshots and [VERIFICATION.md](VERIFICATION.md) in sync with verified releases.

Never commit credentials, personal save data, `node_modules/`, generated builds, or local browser artifacts. The gitignore excludes these paths. [Third-party notices](../THIRD_PARTY_NOTICES.md) cover bundled runtime dependencies.

## How to play

1. Each clue describes a group of filled squares in that row or column.
2. A clue of **3** means three filled squares together. **1 1** means two single filled squares, with at least one empty square between them.
3. Choose **Fill** for a square that belongs to a group, or **Cross** for an empty square.
4. Resolve every square to finish. A mistake costs one life in Standard mode; Relaxed mode has no life limit.

**Controls:** Tap a square, or drag along one row or column. A stroke stops at its first mistake. On a keyboard, **F** chooses Fill, **X** chooses Cross, and **Escape** opens Pause.

The in-game **How to play** includes short interactive examples. **Pause** lets you resume, start over, or return home.

## Install and play offline

Open [the live demo](https://nonogram-game.pages.dev/) and wait for **Ready offline** before disconnecting.

- **iPhone / iPad:** Open in Safari, then choose Share → Add to Home Screen.
- **Android:** Use your browser's Install app or Add to Home screen option.
- **Desktop:** Play in a tab, or install through a browser that supports web apps.

The fullscreen button requests immersive mode where the browser supports it. iOS may keep the time and battery indicators visible.

Progress and statistics stay in the current browser or installed app. There is no account or cloud sync. Clearing site data removes your saves, and browser tabs may have separate storage from an installed iOS app. When **Refresh app** appears, it saves before applying the update.
