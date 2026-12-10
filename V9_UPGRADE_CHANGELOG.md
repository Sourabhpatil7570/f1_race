# F1 Circuit V9 — actual code changes

This is a source-level upgrade of the supplied V8 archive. Existing track definitions, elevation data, menus, pit stops, HUD, minimap, and race systems were retained.

## Implemented

- **AI racing:** multi-point look-ahead speed targets and lane selection when a slower car blocks the preferred path; smoother lateral movement and passing state.
- **Player physics:** speed-dependent aerodynamic grip, tire temperature response, stronger tire-wear feedback, and small suspension travel animation.
- **Damage:** impact-based damage affects top speed and visibly deflects the front-wing elements.
- **Yellow flag:** significant impacts trigger a local yellow warning and temporarily reduce AI target speed.
- **Track limits:** cooldown-based warnings; repeated excursions add a 3-second penalty. Finished time and classification include the player's penalty.
- **Timing:** sector split messages at thirds of the lap and engineer callouts when browser speech synthesis is available.
- **Qualifying:** a new setup option runs a three-lap solo session without AI opponents.
- **Replay:** V replays the last completed player lap from recorded position samples; V exits early. This is not a full multi-car race replay.
- **Cameras:** C cycles existing views plus a new broadcast-style front/side camera; B selects broadcast and swaps its side.
- **Audio:** layered synthesized engine harmonics and filtered noise, plus optional spoken engineer messages.
- **Trackside markers:** braking boards are generated before lower-speed corner zones from each circuit's speed profile. These are visual cues, not surveyed braking references.
- **Performance:** render pixel ratio capped at 1.35 to reduce high-DPI fill-rate cost.

## Verification

- All JavaScript modules pass `node --check` syntax validation.
- Static feature checks passed for each implementation group listed above.
- ZIP integrity is checked after packaging.
- A full browser gameplay run could not be verified in the build environment; please test in a normal desktop browser using the local-server instructions in README.md. Three.js is loaded from jsDelivr, so internet access is required.

## Known simplifications

- Physics are an arcade-simulation approximation, not a professional F1 vehicle-dynamics model.
- Damage is a visual/performance approximation, not deformable mesh destruction.
- Qualifying is a three-lap solo session, not a Q1/Q2/Q3 weekend.
- Replay records the player car only; AI cars are not replayed.
- Flags currently cover local yellow-flag incidents and track-limit penalties; the full FIA flag/penalty rulebook is not implemented.


## Circuit and pit-lane spreadsheet integration
- Added `PIT_LANE_DATA_IMPLEMENTATION.md` documenting the supplied workbook mapping and its limits.
- Added circuit direction, pit-side, speed-limit, and entry/exit landmark metadata for existing game tracks.
- Connected pit speed limiting to per-circuit values (60 km/h for Monaco/Singapore; 80 km/h for the other configured circuits).
- Entry/exit descriptions remain metadata because the workbook does not contain geographic coordinates or curve indices for those landmarks.
