# Circuit and pit-lane data update

Source: `f1_2026_circuit_and_pitlane_data.xlsx`, sheet `F1 2026 Circuits Data`.

## Implemented
- Added the supplied circuit direction, pit-lane side, speed limit, pit-entry landmark and pit-exit landmark as track metadata for circuits already present in the game.
- Pit-side selection now honours an explicit `pitSide: 0` or `pitSide: -1` rather than treating zero as missing.
- Pit-lane speed limiter now reads each circuit's configured speed: Monaco and Singapore use 60 km/h; the other configured circuits use 80 km/h.
- Existing automatic pit-road generation remains as the geometry fallback.

## Important accuracy limitation
The workbook supplies entry/exit locations as natural-language descriptions (e.g. “Turn 20 ...”), not coordinates or sampled centreline indices. The descriptive landmarks are recorded in the track configuration, but they have **not** been converted into exact physical entry/exit geometry in this update. The current pit lane is still generated automatically around a suitable straight. Circuit direction is recorded as source metadata; no centreline was reversed solely from this text because the correct point order must be checked against the source geometry first.

The workbook includes 22 rounds, while this game build has fewer corresponding circuit layouts. Metadata is only attached to keys that already exist in the game; this does not create the other circuits.
