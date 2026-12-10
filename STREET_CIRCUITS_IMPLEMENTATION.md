# Street Circuit Upgrade — implementation notes

## Added circuits
- **Circuit de Monaco** — Monaco — nominal source length 3.337 km
- **Marina Bay Street Circuit** — Singapore — nominal source length 4.928 km
- **Las Vegas Strip Circuit** — United States — nominal source length 6.201 km
- **Baku City Circuit** — Azerbaijan — nominal source length 6.003 km

All four are registered in `js/tracks.js`, so the existing data-driven track-selection menu discovers them automatically. Centre-line control points are based on the public `bacinger/f1-circuits` GeoJSON traces and converted from longitude/latitude to local metres. The sampled traces preserve the source order and broad corner/straight sequence; the game scales each control polyline to its published nominal lap length (the interpolated curve can differ slightly). Because control points were thinned for this game and the renderer applies Catmull–Rom interpolation, this is a **geodata-derived game approximation**, not a survey-grade or officially certified replica. Review the generated previews in-game before calling them verified replicas.

## Elevation profile update (four newer circuits)
- `js/elevation.js` now uses denser 26-point lap profiles for Shanghai, Jeddah, Austin and Yas Marina, rather than the earlier 8-point placeholders.
- Shanghai is constrained to a mostly flat 4.5–11.2 m profile; the FIA 2026 Chinese GP media kit lists maximum uphill/downhill gradients of 3% / 8% and a 5.45 km lap. Reference: https://www.fia.com/sites/default/files/media_kit-formula_1_heineken_chinese_grand_prix_2026.pdf .
- Austin preserves the signature uphill approach to Turn 1 and rolling changes through the lap. The profile is an approximation because published sources differ in how they describe the Turn 1 climb versus full-lap elevation change. References: https://www.formula1db.com/circuits/cota and https://www.gtamerica.us/documents/notice/1357/1458891346ab3b1c866bbefd3bd1fe.pdf .
- Yas Marina is mostly flat with its notable crest near Turn 3 and about 10.7 m of total variation. References: https://www.formula1.com/en/latest/article/highs-and-lows-which-f1-track-has-the-most-elevation-changes-.7I9JEcBw3R2AqXbnJ6hyvc and https://author.myconnect.ae/-/media/yasconnect/project/ymc/venuehire/yas-marina-circuit-overview.pdf .
- Jeddah remains nearly level, consistent with its coastal street-circuit setting; detailed public surveyed elevation samples were not found.
- **Accuracy note:** these are terrain-informed approximations, not surveyed GPS/DEM samples. The profile is interpolated and smoothed by `trackData.js`; precise per-metre elevation and local banking are not represented. The Austin profile is especially approximate and should be replaced with licensed survey/DEM or telemetry data when available.

## Changed files
- `js/tracks.js` — added reusable `streetTrack()` conversion/calibration helper and four new data-driven circuit definitions, with city theme and street-scene settings.
- `js/track.js` — added reusable themed urban building blocks and themed silhouettes (Monaco harbour craft, Las Vegas Sphere-inspired marker, Baku tower silhouettes); street circuits no longer receive the existing forest rows. Urban placement checks nearby road clearance. Existing track wall/collision generation remains in place.
- `js/elevation.js` — added clearly labelled illustrative elevation profiles for the four circuits. These are estimates, not surveyed elevation measurements.

## Source data
- Dataset repository: https://github.com/bacinger/f1-circuits
- Monaco (`mc-1929.geojson`): https://raw.githubusercontent.com/bacinger/f1-circuits/master/circuits/mc-1929.geojson
- Singapore (`sg-2008.geojson`): https://raw.githubusercontent.com/bacinger/f1-circuits/master/circuits/sg-2008.geojson
- Las Vegas (`us-2023.geojson`): https://raw.githubusercontent.com/bacinger/f1-circuits/master/circuits/us-2023.geojson
- Baku (`az-2016.geojson`): https://raw.githubusercontent.com/bacinger/f1-circuits/master/circuits/az-2016.geojson

The upstream repository declares an MIT licence. The upstream GeoJSON metadata lists the nominal lengths and start/finish reference elevations used for the configuration.

## Validation report
- JavaScript syntax checked with Node.js `--check` for `tracks.js`, `track.js`, `elevation.js`, `main.js`, `game.js`, and `trackData.js`: passed.
- Dynamic menu integration: definitions use the existing `TRACKS` registry and no hardcoded menu entries were added.
- Existing physics, AI, pit, HUD, and race setup modules were not rewritten.
- **Not performed:** browser-based race starts, visual screenshot review, AI cornering, wall collision, pit entry/exit, day/night lighting, performance profiling, or regression testing of existing circuits. No browser runtime was available in this execution, so these must be tested before treating the circuits as fully validated.
- Pit-lane geometry continues to use the project's generic pit generator; exact real-world pit-lane geometry has not been independently traced or validated for these new circuits.

## Follow-up fix: start direction, start/finish gantry and architecture
- **Singapore:** reversed the sampled loop while preserving its source start/finish reference, to correct the opposite travel direction reported during gameplay.
- **Monaco:** re-indexed the closed trace to a start-line reference near the Sainte-Dévote approach and reversed the loop so the opening segment heads toward Sainte-Dévote. This is a trace-level placement correction; it still needs visual confirmation in the running game against the official map.
- **Start/finish gantry:** fixed a rendering omission by adding the gantry group to the scene. Added five illuminated red start lights and a dark fascia; the existing chequered start stripe remains aligned with `START_INDEX`.
- **City architecture:** reduced the number of building placement sites for performance, added separated window grids, floor bands, balconies and theme-specific roof treatments (Singapore tower setbacks, Las Vegas neon fascia, Monaco balconies/terraces, Baku parapets/raised roofs). Buildings remain procedural approximations rather than exact scanned replicas of named real buildings.
- **Authoritative layout references used for review:** FIA Monaco circuit map (2025): https://www.fia.com/system/files/decision-document/2025_monaco_grand_prix_-_race_directors_event_notes_-_circuit_map_pit_lane_map_ers_battery_containment_area_red_zones.pdf ; FIA Singapore circuit map (2025): https://www.fia.com/system/files/decision-document/2025_singapore_grand_prix_-_event_notes_-_circuit_map_pit_lane_emergency_exits_map_and_quarantine_zone.pdf . The game trace still originates from the public bacinger/f1-circuits GeoJSON listed above; it has not been independently surveyed against these maps point-by-point.
- **Validation for this follow-up:** JavaScript syntax checks are run for all project JS modules. Browser gameplay and screenshot validation are not available in this environment, so the exact Monaco start marker and Singapore travel direction must be confirmed in-game.


## Monaco start/finish and elevation update (2026-10-22)
- Re-indexed the Monaco centre-line to point 38 of the source trace, on the main/pit straight immediately before Sainte-Dévote; kept the trace's forward order so Turn 1 is reached in the correct direction. This location was cross-checked against the FIA Monaco circuit map (3.337 km centreline).
- Replaced the coarse Monaco elevation curve with the public Plotaroute Monaco Circuit profile sampled at 90 m intervals, normalized from its 3.503 km route to lap fraction. This is terrain-model data and not a surveyed road-surface profile; the game applies its existing smoothing.
- References: FIA 2025 Monaco circuit map https://www.fia.com/system/files/decision-document/2025_monaco_event_-_circuit_map_-_monaco_2025_revised.pdf ; Plotaroute elevation profile https://www.plotaroute.com/routeprofile/2955033
