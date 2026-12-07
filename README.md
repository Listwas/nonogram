# Nonogram

A picture logic puzzle where row and column clues tell you which squares to fill or cross out. Play freshly generated puzzles in three sizes.

**[Play the live demo](https://nonogram-game.pages.dev/)**

<p align="center">
  <img src="docs/images/gameplay.png" alt="Nonogram gameplay on a phone-sized screen" width="300">
</p>

## Features

- 5 × 5, 10 × 10, and 15 × 15 puzzles, plus a random size.
- Boards checked for a unique solution and solvability through line deductions.
- Tap a square or drag along a row or column. Choose Standard mode with three lives or Relaxed mode with no life limit.
- Resume an automatically saved game and review local stats. Play offline after the initial download.

## Tech stack

React, TypeScript, Vite, Web Workers, IndexedDB, and a service worker.

## Run locally

With Node.js 22.12 or newer:

```sh
npm ci
npm run dev
```

Open the address printed by Vite. Use `npm run build` and `npm run preview` to try the production build.

## Tests

Run `npm test` for unit tests. The [development guide](docs/DEVELOPMENT.md) covers browser tests, controls, offline play, and deployment. [Release verification](docs/VERIFICATION.md) records the published checks.

Original project code has no selected license. See [Third-party notices](THIRD_PARTY_NOTICES.md) for dependency licenses.
