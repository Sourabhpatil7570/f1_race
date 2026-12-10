# V11 – Realistic F1 car upgrade

## What changed
- `js/car.js` rewritten. Procedural, ground-effect-era F1 car built from lofted (super-elliptic) bodywork, NACA-style wing sections and extruded plates. No external model, so there is nothing to fail loading.
- Bodywork: sculpted nose and monocoque, cockpit, halo, helmet + visor, airbox, shark fin, undercut sidepods with inlets, bargeboards, floor with edge fences, diffuser with strakes, crash structure, mirrors, 4-element front wing with endplates, rear wing with beam wing and a separate DRS flap.
- Wheels: lathe slick tyres with rounded shoulders and a compound-coloured sidewall band, spoked rims, brake discs, calipers, tie-rods, wishbones that hinge with the suspension.
- Materials: clearcoat paint with a UV livery atlas (stripes, swoosh), satin carbon, titanium halo, tinted visor, rubber tyres. Race numbers are flat quads on flat panels (fin, endplates).
- One shared geometry kit; every car (player, AI, ghost) is an instance with its own livery. Geometry merged by material (~39 draw calls/car).
- AI cars get own colour, accent and number (`js/ai.js`). Player is #27, red/white (fictional livery).
- Optional sky reflections on the cars only (`initCarEnvironment`); cars fall back to direct lighting if it fails.
- Soft contact shadow incl. tyre patches replaces the hard black disc.

## State-driven animation (visual only; physics untouched)
- Pitch from real speed change (dive on braking, squat on power), roll from steer x speed, downforce squat. The old whole-car roll in `game.js` was replaced by chassis roll so tyres stay on the ground.
- Wheels spin from vehicle speed (inner wheel slower in turns, rear spin-up under wheelspin); front wheels steer with Ackermann.
- Brake discs glow after sustained heavy braking from speed.
- DRS flap opens only when the game reports `player.drs`. AI cars never show DRS (the game has no AI DRS).
- Underfloor sparks: when road curvature x speed^2 indicates a compression, or a kerb hit at speed (`js/fx.js` spark pool).
- Wheelspin smoke: throttle at low speed with low grip (wet, worn tyres, grass). Rain spray from rear tyres.
- Tyre sidewall colour follows the fitted compound, including after pit stops.

## Not implemented (be aware)
- No physical suspension, DRS or tyre model: all of the above are visual effects only.
- Real-time shadow maps stay off (existing performance choice); contact shadow only.
- The livery is generic/fictional, not an official team design.
