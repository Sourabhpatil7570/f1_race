# V16 — real F1 car, grounded tyres, realistic motion

## Tyres no longer sink into the track
- **Cause:** to stop road layers flickering, the asphalt, lines and kerbs were *pulled toward the camera* in the depth buffer (`polygonOffset` with negative values). That made the road draw over the bottom ~10 cm of every tyre, worse at low camera angles.
- **Fix:** the layering now only ever *pushes lower layers away* (`layerOffset` in `track.js`). Terrain and grass banks are pushed furthest back. Cars are never covered by the road.
- Cars now ride **on top of kerbs** (+4.3 cm) and the **pit-lane surface** (+2.2 cm) instead of sitting inside them. This applies to the player and the AI.

## New car model (2022+ regulations, `js/car.js`)
- Real dimensions: 5.6 m long, 2.0 m wide, 3.6 m wheelbase, ~0.95 m tall.
- **18" wheels**: 720 mm low-profile tyres, 305 mm front / 405 mm rear, aero wheel covers, coloured compound band.
- Long low nose sitting on a **4-element front wing** whose tips sweep up into rounded endplates.
- **Downwash sidepods** with a letterbox inlet and deep undercut; triangular roll-hoop airbox with T-cam; small shark fin.
- **Halo** with centre pillar, mirrors on stalks, cockpit with driver, headrest and a **working steering wheel**.
- Wide **ground-effect floor** with edge wing and fences, **diffuser** with strakes, crash structure with rain light, single exhaust.
- **Rear wing**: swan-neck pylons, mainplane + DRS flap (opens with DRS), double beam wing, curved endplates.
- Push/pull-rod style wishbones that move with the suspension.
- Livery: exposed carbon on the lower bodywork, team name on the engine cover, numbers on the nose and wing endplates.
- Distant-car stand-in (LOD) rebuilt to the same proportions.

## Motion
- Stiff, realistic platform: about 0.7° pitch under braking, about 0.6° roll in corners, ride height drops ~1.4 cm with downforce at top speed.
- **Suspension compresses in dips** and over crests (Eau Rouge, Raidillon) from the actual vertical load.
- Steering wheel turns with your input. Front wheels steer with Ackermann. Wheels spin at the real rate for the tyre size.

## Cameras (C to cycle)
- **Chase:** TV-style, low (2 m) and close (7 m). It stays locked at any speed and swings smoothly through corners.
- **Cockpit (new):** the driver's eye behind the halo and its centre pillar. You see the front tyres, wishbones, mirrors and steering wheel. Your head leans with cornering G and nods under braking; kerbs shake the view.
- **T-cam (new):** above the airbox, looking over the helmet.
- Far chase, drone and broadcast are kept.

## Other
- If you don't pick a tyre within 5 s of stopping in the pit box, the crew fits a sensible compound (useful on gamepad or touch).
