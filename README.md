# EaseBridge

Tiny Vue 3 playground for matching three exponential ramps with a cubic-bezier bridge.

![App preview](./app-preview.png)

## Highlights
- Instant charts while you tweak durations, value targets, and easing control points.
- Computes natural log rates `r = ln(end/start) / duration` for each segment.
- Converts control points to slopes `E'(0) = y1/x1`, `E'(1) = (1 - y2) / (1 - x2)` and back `y2 = 1 - E'(1) * (1 - x2)`, `y1 = E'(0) * x1`.
- Shows alignment ratios `k12 = r2 / r1` and `k23 = r2 / r3` to compare animation speed.

## Run locally
- `npm install`
- `npm run dev` to open Vite dev server
- `npm run build` to produce a static bundle in `dist/`
