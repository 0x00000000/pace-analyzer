# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run dev`: Vite dev server with HMR at http://localhost:5173/
- `npm run build`: type-checks (`tsc -b`), then builds into `dist/`. `vite.config.ts` sets `base: './'`, so the build works from any folder.
- `npm run lint`: ESLint (typescript-eslint, react-hooks, react-refresh)
- `npm run preview`: serves the built `dist/`
- `npm test`: runs the tests once (`vitest run`); `npm run test:watch` runs Vitest in watch mode. Tests sit next to the code as `*.test.ts(x)`; component tests use React Testing Library with jsdom.

## Project

This is a React 19 + TypeScript + Vite app for analysing a Runkeeper run. The user pastes the raw JSON of an activity into a textarea (`JsonInput`), adjusts the pace and smoothing settings (`Controls`), and presses **Process**. The app then shows a pace-by-distance chart (`Chart`) with stats and a track map (`TrackMap`) that follow the chart's zoom and hover. `TrackMap` is rendered inside `Chart`, not by `App`. `InfoBox` is the help dialog.

### Data flow

- `App.tsx` owns all state; settings are held as strings, as typed. On Process it builds a new `Route`, calls `setSettings(...)` (invalid or empty values keep the defaults; see `Route.setSettings`), then `loadData`. The settings must be set **before** `loadData`, which computes the pace. A failed load still replaces the route, so the chart is cleared, and the error message goes to `JsonInput`'s `error` prop.
- `src/models/route.ts` (`Route`, default export; `TrackData` type export) parses and validates the JSON and builds `TrackData[]` (`time` ms, `distance` m, `pace` min/km, `lat`, `lon`). `loadData` throws an `Error` with a user-facing message when the data can't be loaded.
- Pace is computed over a sliding time window, then smoothed by averaging neighbouring points. A pace of 0 means "no distance covered": it isn't plotted, and smoothing leaves it out of the averages. `paceLimit` caps the chart's Y axis.
- Pauses: time and pace use only `deltaTime`; `deltaPause` and the point `type` are never read. This relies on `deltaTime` leaving out paused time (as `makeRun` models it: `deltaPause` adds only to `timestamp`).
- `Chart` stores its zoom and last-hovered point together with the `Route` they belong to, so a new route resets them. The wheel listener is native and non-passive so it can call `preventDefault`.
- Pure helpers live in `src/utils/`. Use `minMax` from `array.ts` instead of `Math.min(...array)` / `Math.max(...array)`: spreading a long track can exceed the engine's argument limit.

### Tests

- Helpers are in `src/test/fixtures.ts`: `makeRun(steps)` builds a Runkeeper-shaped JSON string, `steady(...)` makes uniform steps, `trackPoint(...)` makes a `TrackData`.
- `src/test/setup.ts` loads jest-dom matchers and adds a minimal stand-in for `<dialog>`'s `showModal()`/`close()`, which jsdom lacks (it only toggles `open` and fires `close`).
- Vitest globals are off, so component tests must call `cleanup()` in `afterEach`.
- CSS Module class names are not scoped in tests (`classNameStrategy: 'non-scoped'`), so a test can query a plain class such as `.statValue`.

### Input data format

The data comes from Runkeeper's `https://runkeeper.com/ajax/pointData?tripUuid=<uuid>` endpoint (noted in `rdme.txt`). The real samples `example.json` (about 180 points, a 16-minute run) and `example-big.json` (about 2,300 points, a 2.5-hour run) are kept locally in `samples/`, which is git-ignored. Ask the user for them if the folder is missing, and use `makeRun` in tests, never the samples. The top-level object contains:

- `points[]`: the GPS track. Each point has `latitude`, `longitude`, `altitude`, `accuracy`, `timestamp` (ms since start), `deltaTime`, `deltaDistance` (meters), `deltaPause` and `type` (`StartPoint`, `TripPoint`, `PausePoint`, `ResumePoint` or `EndPoint`).
- Summary stats stored as **strings**: `statsDistance` (km), `statsSpeed`, `statsPace`, `statsElevation`, `statsCalories`, `statsDuration` (e.g. `"16:12"`). `unAdulteratedStatsDuration` is the duration in seconds as a number.
- `activityType` (e.g. `"RUN"`), `distanceSplits`, `trainingSplits`, `chartData`, `feedData`.

## Conventions

- Components live in `src/components/<Name>/index.tsx` and export a named function. Styles sit next to them in `styles.module.css` (CSS Modules), imported as `styles`.
- Components are controlled: the parent owns the state and passes `value` and `onChange`.
- The TS config enables `verbatimModuleSyntax` (use `import type` for type-only imports), `erasableSyntaxOnly` (no `enum`s or parameter properties), and `noUnusedLocals` / `noUnusedParameters`.
