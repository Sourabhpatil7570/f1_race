# Day mode and new circuits changelog

- Removed the time-of-day row from the race setup menu.
- Restricted settings to `time: 'day'`; legacy saved or URL night settings resolve to daytime.
- Forced the game renderer to daytime lighting and disabled the dense street-light InstancedMesh and SpotLight path to reduce rendering overhead.
- Added Shanghai International Circuit (`shanghai`, 5.451 km), Jeddah Corniche Circuit (`jeddah`, 6.174 km), Circuit of the Americas (`austin`, 5.513 km), and Yas Marina Circuit (`yas-marina`, 5.281 km).
- Added illustrative elevation profiles for the four new circuits; these are estimates, not measured per-point elevation.
- Configured each new circuit's pit-side and reused the existing procedural pit lane with entry, fast lane, pit box and exit.

## Data and validation notes

- Circuit trace source: https://github.com/bacinger/f1-circuits (MIT). Traces are simplified subsets of the source GeoJSON and scaled to nominal published lap length; they should not be described as surveyed/official engineering geometry.
- Pit entry/exit are procedural, positioned on a low-curvature straight according to the current game algorithm. They are not traced from exact real-world pit-lane GPS coordinates.
- All JavaScript files pass `node --check`. Browser gameplay and visual validation have not been performed in this environment.
