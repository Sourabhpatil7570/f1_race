# Visual upgrade: realistic circuit details, balanced performance

## Implemented

- Added a subtle pair of rubbered-in racing-line strips following the circuit centreline. These are visual-only meshes and do not change grip or car physics.
- Added painted two-column, staggered starting-grid boxes and transverse row markers behind the start/finish line.
- Converted grandstand spectator blocks from one mesh per spectator to per-colour `InstancedMesh` batches. The crowd impression is retained while reducing draw calls substantially.
- Preserved day-only mode, existing track definitions, car handling, AI, race modes, pit logic and existing circuit generation.

## Validation

- All JavaScript files passed `node --check`.
- Confirmed all four added track keys remain in `js/tracks.js` and the settings restrict `time` to `day`.
- Confirmed the project ZIP can be opened and contains the expected source files.
- Browser gameplay, screenshots, FPS measurements, and visual inspection of pit entry/exit were not available in this environment; those require a browser run.
