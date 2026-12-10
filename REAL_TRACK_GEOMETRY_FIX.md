# V10.2 — Real circuit geometry correction

- Replaced the hand-drawn/approximate coordinate outlines for Red Bull Ring (Spielberg), Bahrain, Miami, Montreal, Zandvoort, Mexico City and Lusail with sampled centre-line traces from the public `bacinger/f1-circuits` GeoJSON dataset.
- Yas Marina already used a trace from the same dataset and remains included.
- Replaced the fictional `Classic Loop` menu entry with Suzuka, using sampled centre-line coordinates from the same dataset, so the track menu contains real circuits rather than a placeholder loop.
- Kept the existing Three.js game, track selection, 2D map, race systems, and pit/elevation systems intact. The game converts geographic coordinates into local coordinates and calibrates scale to the listed circuit length.
- These are game-simplified sampled centerlines, not surveyed CAD data. Pit lane geometry and elevation profiles are still generated/estimated by the existing game systems and are not claimed to be survey-accurate.

## Data source and license

Circuit centerline traces: https://github.com/bacinger/f1-circuits — MIT License. The data is sampled/thinned for game rendering while preserving the recognizable real circuit layout.
