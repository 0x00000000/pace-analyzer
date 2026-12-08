# Running Assistant

A small web app for analysing a Runkeeper run. Paste the raw JSON of an activity, press **Process**, and see your pace along the distance of the run, with a map of the track.

![Pace chart and track map](docs/screenshots/chart.png)

## Features

- **Pace by distance chart**: pace (min/km) along the run, computed over a sliding time window and smoothed.
- **Zoom and pan**: zoom with the mouse wheel, drag to move along the run.
- **Stats**: pace, distance and time at the hovered point, and the average pace, distance and time of the visible section.
- **Track map**: the route, with the visible section and the hovered point highlighted.
- **Adjustable settings**: pace window, smoothing and the pace limit of the chart.

## Getting the data

The app reads the JSON from Runkeeper's point data endpoint:

```
https://runkeeper.com/ajax/pointData?tripUuid=<uuid>
```

While logged in to Runkeeper, open the link above with the trip UUID of your activity, and copy the whole response into the app.

## Settings

| Setting | What it does |
|---|---|
| **Pace window (sec)** | The pace at each point is calculated over this period of time. |
| **Neighbours count** | Averages the pace with this many points before and after each point. `0` turns smoothing off. |
| **Max deviation (%)** | If the neighbours before and after a point differ by more than this, the average isn't used. |
| **Pace upper limit (min)** | The chart doesn't show pace values above this limit (e.g. walking or standing). |

Press **Help** in the app for the same explanation:

![Help dialog](docs/screenshots/help.png)

## Development

Requires Node.js and npm.

```bash
npm install
npm run dev        # dev server at http://localhost:5173/
npm test           # run the tests once
npm run test:watch # run the tests in watch mode
npm run lint       # ESLint
npm run build      # type-check and build into dist/
npm run preview    # serve the built dist/
```

The build uses relative asset paths, so `dist/` can be served from any folder.

Built with React 19, TypeScript and Vite. Tests use Vitest and React Testing Library.
