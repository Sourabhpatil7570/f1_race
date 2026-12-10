# V18 — smooth, stable car motion

Measured with a per-physics-step probe (car height, pitch, heading and camera recorded at 120 Hz while driving at 250+ km/h, then high-pass filtered to isolate wobble).

## 1. Camera shake (main cause of the "unstable" feel)
- The chase and cockpit cameras added a **new random offset every frame** (speed shake + kerb shake). Every frame jumped somewhere new, so the whole picture twitched. On camera rotation the jolt was about 100× larger than the car's own motion.
- Replaced with a **smooth vibration** made of layered sine waves that fades in and out. Kerbs still rumble and top speed still has a faint buzz, but nothing jerks. Camera wobble is down 10–20×.
- The chase camera swings less in corners (yaw follow 5 → 7.5).

## 2. Car bobbing on hills (Spa, Spielberg, Interlagos…)
- The car's position along the lap (`fracIndex`) was projected onto the tangent of the *nearest* track sample. Every time the nearest sample changed, the position jumped, by up to 6 cm in corners. On a slope each jump became a small bump in ride height and pitch, many times per second.
- `fracIndex` now measures between the section lines of the two surrounding samples, so it is **continuous**. A new `lateralF` gives a continuous sideways offset.
- Result: high-frequency height wobble on Spa is down ~30× (0.0012 → 0.00004 m per step²).

## 3. Steering and suspension feel
- Keyboard steering builds up progressively, returns smoothly instead of snapping, and gives slightly less lock at very high speed, so taps no longer make the car dart.
- Softer wheel hop and body vibration on kerbs and when bottoming out. Gentler step up onto kerbs and the pit-lane surface.
- The test autopilot uses smooth throttle (it no longer flicks the pedal on and off).
