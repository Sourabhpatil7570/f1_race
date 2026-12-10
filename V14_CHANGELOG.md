# V14 — full race game

Built on v13 (all tracks, scenery, cars, elevation, pit lane and camera features are kept).

## Race strategy
- Five compounds: Soft, Medium, Hard, **Inter**, Wet. Grip depends on compound, track wetness and wear, with a grip cliff past ~72 % wear (`js/strategy.js`).
- Tyre life is scaled to race length, so strategy matters in a 5-lap race and in a 20-lap race. Short races never force a stop.
- **Two-compound rule** in dry races of 5+ laps: finish without using two dry compounds and you get +30 s. The HUD shows `2C` until you've satisfied it, and the engineer reminds you.
- AI cars wear their tyres and **make real pit stops**. Each car has a 1- or 2-stop plan, stops opportunistically under SC/VSC, reacts to rain at slightly different times, and double-stacks behind a teammate. Each team has its own pit box.

## Smarter AI, 20-car grid
- Up to **19 opponents** across 10 fictional teams (car pace × driver skill, aggression, consistency; `js/teams.js`).
- AI follows a computed **racing line** (outside–apex–outside, `js/raceline.js`).
- Overtakes on the inside of the next corner with late braking. Defends with one move. Uses DRS within 1 s and the slipstream.
- **Mistakes:** lock-ups, running wide, spins (more in the wet, on worn tyres, and from less consistent drivers). Rare crashes and mechanical failures cause DNFs.
- Lapped cars move aside under blue flags.
- Far cars swap to a 1-draw-call stand-in (LOD), so 20 cars stay playable.

## Controls
- **Gamepad** (standard mapping): RT/LT analogue throttle/brake, left stick steering, A DRS, X ERS, Y camera, B recover, RB/LB gears, Start pause, Back map. D-pad/stick + A navigate every menu.
- **Touch controls** on phones and tablets: steer buttons, GAS, BRAKE, DRS, ERS, camera, map, pause, optional **tilt steering**.
- Analogue braking. Space = full brake, S = partial.

## Game modes
- **Quick race:** choose grid position (back / midfield / pole), team, laps, opponents, weather, safety car.
- **Race weekend:** Q1 → Q2 → Q3 knockout (bottom 25 % out each round), then the race from your grid slot. AI qualifying times use the same speed model they race with. Pick your race start tyre after qualifying.
- **Championship:** 6 / 12 / 23-round calendars, full weekends or races only, points 25-18-15-12-10-8-6-4-2-1, +1 for the fastest lap in the top 10 (the 2019–2024 rule), drivers' and constructors' standings, random weather per round. Progress is saved in the browser.
- **Time trial:** unchanged, ghost of your personal best.

## Race control
- **Safety car** (with its own car and light bar). The field queues behind it, the SC comes in through the pit lane, and the leader controls the restart. Overtaking under SC/VSC = +5 s.
- **Virtual safety car:** speed limited for everyone.
- Flag banner: yellow, SC, VSC, blue, green, chequered. Ignoring blue flags = +5 s.
- **Fastest lap** tracked live (purple in the tower).
- Lapped cars finish when they next cross the line after the leader. Results show gaps, laps down, DNFs, stops and points.

## Weather
- **Dry / Changeable / Rain.** Changeable brings a shower mid-race. Rain may stop and the track dries. Track wetness builds and fades gradually.
- Sky, fog, light and rain streaks follow the current intensity. There's spray behind cars and a flashing rain light.
- The engineer warns when rain is ~2 laps away and calls the crossover to inters/wets/slicks.

## Gearbox and sound
- Real **8-speed gearbox**: auto or manual (X/Z keys, RB/LB on a pad). Rev limiter, shift cut, lugging in too high a gear.
- The engine sound now follows real RPM (shift saw-tooth), with a stuttering rev limiter.

## HUD
- Timing tower: top 3 + cars around you, tyre compound, gaps, PIT/OUT, fastest lap.
- Gear + DRS available/active, shift lights, weather/track state, flag banner, position out of field size.
- New results/qualifying screen and pause menu with a controls reference.

## Settings
Setup now has Mode, Laps (1–20), Opponents (0–19), AI skill, Start position, Team, Start tyre, Weather, Safety car on/off, Gearbox, Graphics (Low = lower resolution, no antialiasing, closer LOD).

## Files
- New: `js/teams.js`, `js/strategy.js`, `js/raceline.js`, `js/weather.js`, `js/input.js`, `js/season.js`, `js/racecontrol.js`.
- Rewritten: `js/game.js`, `js/main.js`, `js/settings.js`, `js/ai.js`.
- Changed: `js/hud.js`, `js/audio.js`, `js/fx.js`, `index.html`, `styles.css`.

## Notes
- Test hooks: `window.__f1.ff(seconds)` fast-forwards the simulation, and `__f1.auto = true` lets a simple autopilot drive.
- Tilt steering hasn't been tried on a real phone. If it steers the wrong way, flip the sign in `input.js` (`touch.tiltSteer`).
- Saved data: `f1_setup`, `f1_season`, `f1_weekend`, `f1_pb_*` in localStorage.
