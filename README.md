# F1 Racer (Three.js) — V18

**V18:** smooth, stable car motion: no more random camera jolts, no height bobbing on hills, calmer steering. See `V18_SMOOTH_CHANGELOG.md`.


**V17:** car restyled after real modern F1 cars: undercut sidepods, matte two-tone livery with carbon and sponsor panels, tyre lettering. See `V17_LOOK_CHANGELOG.md`.


**V16:** real 2022+ F1 car model, tyres sit on the road (depth-offset fix), realistic suspension, cockpit and T-cam views. See `V16_CAR_CHANGELOG.md`.


**V15:** graphics overhaul: real-time shadows, procedural sky with clouds, image-based lighting, PBR asphalt, wet-track reflections, bloom and colour grading, Low/High/Ultra quality. See `V15_GRAPHICS_CHANGELOG.md`.


**V14:** 20-car grid, AI pit strategy, five tyre compounds, race weekends (Q1/Q2/Q3), championship mode, safety car / VSC / flags,
dynamic weather, 8-speed gearbox, gamepad and touch controls. See `V14_CHANGELOG.md`.
Run (ES modules need a local server, not file://):

    python3 -m http.server 8000     # then open http://localhost:8000
    # or: npx serve

Needs internet once (Three.js loads from jsDelivr CDN).

Controls: W/Up throttle, X/Z gear up/down (manual gearbox), gamepad (RT/LT, stick, A DRS, X ERS, Y camera, RB/LB gears, Start pause), touch buttons on phones, P pause, S/Down light brake/reverse, Space strong brake, Shift DRS (on straights), A D / Left Right steer, R restart, T / Esc change track, M mute, O expand the live circuit map (Esc closes it).


## Enhanced circuit visuals
The project includes textured turf and asphalt, runoff strips, white edge lines, layered Armco barriers,
catch-fence posts, sponsor boards, pit/paddock buildings, grandstands, marshal huts, lighting poles, and a sky gradient.
V9 also updates AI behavior, player physics, damage, timing, penalties, audio, replay controls, and corner braking markers; see the V9 upgrade notes below.

Run with a local server as described above. The game loads Three.js from jsDelivr, so an internet
connection is required.

## Track select
Opening the game shows a track menu (click a card, press 1-8, or arrows + Enter). `T` / `Esc` in a race, or the
"Change track" button on the results screen, returns to the menu. The page URL carries the choice (`?track=silverstone`).

Tracks: 23 real circuits, including Silverstone, Monza, Spa-Francorchamps, Interlagos, Barcelona-Catalunya, Albert Park, Hungaroring, Monaco, Singapore, Las Vegas, Baku, Shanghai, Jeddah, Austin, Spielberg, Yas Marina, Bahrain, Miami, Montreal, Zandvoort, Mexico City, Lusail and Suzuka.
Circuit outlines are based on public GeoJSON centre-lines from bacinger/f1-circuits (MIT), sampled for game rendering and scaled to the listed lap length. See `REAL_TRACK_GEOMETRY_FIX.md` for the latest corrections and limitations.

### Adding a track
Add an entry to `js/tracks.js` (`name, country, km, laps, n, scale, points[[x,z]...]` in racing direction, first point on a straight =
start/finish). It shows up in the menu automatically. `n` should be roughly track length / 1.6 m.

## Straight walls
Concrete walls (red/white band) line both sides of the main straights only (radius > 400 m, at least 320 m long; detected
automatically per track in `trackData.js`). They are solid: you scrape along them. They flare in from the normal Armco line at
each end. Tweak `WALL_GAP`, `STRAIGHT_RADIUS`, `MIN_STRAIGHT` in `trackData.js`.


## Race setup (new)
Pick a track, then the setup screen opens (Enter = start, Esc = back). Options: **mode** (Race / Time trial), **laps**, **opponents** (0-5),
**AI skill**, **tyres** (Soft / Medium / Hard / Wet: grip vs wear, wet tyres only shine in rain), **weather** (Dry / Rain) and **time of day**.
Choices are saved in the browser and carried in the URL (`?track=spa&laps=5&ai=5&tyre=soft&weather=rain&time=night&mode=race&diff=hard`).
`T` / `Esc` in a race returns to the setup screen of the same track.

## Elevation (new)
Heights come from `js/elevation.js`, generated from `F1_2026_Circuit_Elevation_Data.xlsx` (sheet "Estimated Lap Profiles", % of lap vs relative metres,
with the start/finish line at 0 %). **Those profiles are illustrative estimates, not surveyed terrain** (see the workbook's own "Sources & Method" sheet).
- Road, kerbs, barriers, walls, pit lane, boards and buildings all follow the profile; rolling terrain and a grassy bank hug the road (`js/terrain.js`).
- Hills affect the cars: uphill slows, downhill speeds you up (`GRAV` in `game.js`); cars pitch with the slope; the camera looks along it.
- HUD shows altitude and gradient. Menu cards show each circuit's height range; the setup screen draws its profile.
- Tweak: `ELEV_SCALE` in `trackData.js` (2 = twice as hilly, 0 = flat). Replace any array in `elevation.js` with measured data and everything follows.

## v6: elevation fix + new features
**Fix: track disappearing underground.** The distant ground plane used to sit at the lap's *average* height, so every stretch of road below that
(29-60 % of a lap on most circuits) was buried under it. The plane now sits below the lowest point of the circuit and the terrain mesh sinks to it at
its outer edge, so no ground can cover the road. Checked numerically on all 8 tracks: terrain mesh is below every road/kerb/run-off/pit-lane point. Also: camera near plane 0.1 -> 0.5 and polygon offsets on stacked road layers (less z-fighting
at distance); cars take height + pitch from the road under front and rear axles; chase camera can't dip into the road.

**New:** C = camera (Chase / Far chase / Onboard / Drone) · hold E = ERS boost (battery recharges when braking) · slipstream behind cars ahead ·
five-light start sequence · live timing tower with gaps · ghost car replaying your best lap · kerb/speed camera shake · night/rain sky tint now actually applies.

## v7
- **Car half underground: fixed.** The depth offsets I added to the road layers in v6 pulled the road in front of the car's lower half at the chase-cam angle. Removed; the renderer now uses a logarithmic depth buffer instead, so stacked road layers still don't flicker.
- **Spa elevation moved to the real place.** Bottom of Eau Rouge at T2 (~0.85 km), steepest climb through T3-T4 Raidillon (max ~19 %), then a steady climb up the Kemmel straight to Les Combes. T8-T9 is now a gentle descent.

## v8
- **Forest:** dense rows of conifers / broadleaf trees right behind the Armco on both sides (Spa: deep spruce forest; Monza, Hungaroring, Interlagos, Melbourne: medium; Silverstone, Barcelona: lighter), plus a deeper forest behind. Trees never sit on any stretch of road, the pit complex or grandstands.
- **Pit lane (all circuits):** PIT ENTRY / PIT EXIT boards, entry road, fast lane with garages and numbered doors, pit box with crew, exit road. Barriers and kerbs are opened where the roads cross them. The pit lane sits on the straight next to the start line (or the longest straight if the start isn't on one).
- **Tyre stop:** steer to the pit-side edge at PIT ENTRY. The car is taken over by the pit autopilot (80 km/h limiter), a tyre menu opens (keys 1-4, click, or Enter), the car stops at the box, tyres are changed (2.4 s, wear reset to 0), then you are released on the exit road.


## V9 gameplay upgrade notes

This revision builds on the original V8 project rather than replacing its track data or race setup.

### Implemented in this revision
- AI opponents use a multi-point look-ahead speed target to begin slowing before corners, and choose a free lateral lane when a slower car blocks the preferred lane.
- Player grip now responds to speed-dependent aerodynamic load, tire wear, and a simple tire-temperature model.
- Wheel pivots animate with a subtle suspension movement; front-wing elements visibly deflect when the player car accumulates damage. Significant impacts can trigger a local yellow-flag message, and AI speed is reduced briefly during the yellow period.
- Repeated track-limit excursions trigger warnings and an escalating 3-second penalty. Finished player time and classification include the accumulated penalty.
- Sector split messages and optional spoken engineer callouts use the Web Speech API when the browser supports it. The synthesized engine sound has layered harmonics and filtered noise.
- A qualifying setup option runs a three-lap, no-AI session. The last completed lap can be replayed with **V**; **B** switches to a broadcast-style camera and alternates its side. **C** cycles all camera views.
- Renderer pixel ratio is capped at 1.35 to reduce fill-rate cost on high-DPI displays.

### Controls added
- **C**: cycle chase, far chase, onboard, drone, and broadcast cameras
- **B**: broadcast camera (press again to swap the camera side)
- **V**: replay the last completed lap / exit replay

### Scope and limitations
- Replay playback is a recorded player-car lap, not a full multi-car replay timeline.
- Qualifying currently means a three-lap solo session; a full Q1/Q2/Q3 elimination weekend is not implemented.
- Damage is a lightweight gameplay/visual model, not deformable mesh damage. Tire temperature and downforce are simplified arcade-simulation models.
- Track coordinate datasets and existing scenery are preserved; this revision does not claim new surveyed circuit geometry.
- Speech callouts depend on browser speech synthesis and may vary by OS/browser voice availability.

## Day-only mode and additional circuits

The game now runs every circuit in daytime. The setup screen no longer offers night mode, and saved settings containing `time=night` are sanitized to `day`. Expensive street-circuit spotlight arrays are disabled.

Added circuits: Shanghai International Circuit, Jeddah Corniche Circuit, Circuit of the Americas (Austin), and Yas Marina Circuit. Their simplified centre-line traces are based on the public `bacinger/f1-circuits` GeoJSON dataset (MIT license): https://github.com/bacinger/f1-circuits. The game calibrates each trace to the listed nominal lap length; these are game-ready approximations, not surveyed engineering data.

Pit lane: the existing pit-lane builder creates an entry road, fast lane, pit-box section, and exit road alongside a low-curvature straight. The `pitSide` setting is defined per circuit. Entry/exit placement is generated from the game track geometry rather than represented as a surveyed real-world pit-lane trace.


## V10.1: 2D circuit map + 3D driving polish
- The existing Three.js 3D driving engine, camera views, race setup, AI, pit stops, elevation, and track data remain intact.
- The in-race 2D map now renders at high resolution, centers circuits correctly regardless of their aspect ratio, outlines the track more clearly, and labels the start/finish line plus sector split points.
- Press **O** during a race to expand the live map; it shows the player's heading and all AI cars. Press **O** again or **Esc** to return to the 3D view.
- The map stays lightweight: it is a canvas overlay and does not add a second 3D scene or extra WebGL load.
- Circuit maps are based on the game's existing track coordinates. Where those coordinates are approximations, the map is an in-game representation rather than surveyed engineering data.


## V11 – Realistic F1 cars
See `V11_CAR_UPGRADE_CHANGELOG.md`. Car code lives in `js/car.js` (`createCar({color, accent, number})`, `animateCar(car, speed, steer, dt, state)`).
