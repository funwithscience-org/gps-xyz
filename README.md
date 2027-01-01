# GPS x, y, z and the curve

An interactive explainer about the raw x, y, z coordinates a GPS receiver computes.

- **Part 1** plots about 30 places around London, New York, Dallas, Charleston (West Virginia) or Sydney side on, against a flat line and a circle of the Earth's radius.
- **Part 2** is a globe simulator: pick a city, see which GPS satellites are above the horizon, read their simulated signals, follow the least-squares position calculation, then move the satellites and watch the fix break.

The page is a single self-contained file, `docs/index.html`, served by GitHub Pages from the `docs/` folder.

## What it is and is not

The place coordinates in Part 1 are generated from map positions with the WGS84 formulas, and the simulator generates its signals from the same orbits it then solves with. The page demonstrates the method and its sensitivity; it is not a measurement. The page's own "other side of the argument" section sets this out.

The default constellation is the nominal 24-slot GPS layout, not live orbits. A current YUMA almanac can be pasted in to match a real receiver.

## Data and libraries

- Land outlines: Natural Earth 1:110m (public domain), via the `world-atlas` package.
- Place positions checked against the [GeoNames](https://www.geonames.org/) gazetteer (CC BY 4.0).
- 3D rendering: [three.js](https://threejs.org/) r128 (MIT), loaded from cdnjs.
