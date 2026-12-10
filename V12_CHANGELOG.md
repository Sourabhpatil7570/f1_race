# V12 — core engine & race-control upgrade

## Physics
- **Fixed 120 Hz timestep** with render interpolation. Handling, braking and lap times are identical at any frame rate.
  Particle/skid spawn rates are scaled so effects look the same as before.

## Car contact
- New track-space contact solver for **every pair of cars** (you vs AI, AI vs AI).
  Side-by-side → pushed apart sideways; nose-to-tail → rear car pushed back and speed-capped to the car ahead.
- Damage/yellow flags trigger once per contact (not every frame).
- AI cars are clamped to the asphalt; they can no longer drift into the barriers.

## Race control
- **Pause menu** (Esc / P): Resume, Restart (R), Race setup (T), Change track (L).
- R / T / Esc during a race open the pause menu instead of acting instantly. Key auto-repeat is ignored.
- Esc never quits from the pit tyre menu; pit keys are ignored while paused.
- Window loses focus → keys released and race paused.
- **Q = recover car** (back on the racing line, facing forward). Invalidates that lap for records.

## Timing
- Timing tower shows **real time intervals** measured at the same point on track (timing line every sample), plus `+1 LAP` for lapped cars.
- Results board shows race time / gap to winner (estimated for cars still running) and your personal best.
- **Personal best + ghost saved per track and weather** in localStorage; the ghost of your all-time best appears from lap 1.

## Performance
- Removed `logarithmicDepthBuffer` (it disabled GPU early-z). Road paint, kerbs, pit lane, grid and start line now use
  height-based `polygonOffset`, so there's no z-fighting.
- HUD writes to the DOM only when a value changes.
- Minimap redraws at 20 Hz (30 Hz expanded) instead of every frame.
- Standings sorted once per frame.

## Audio
- Engineer radio no longer cuts itself off: routine calls wait their turn; only urgent ones (flags, penalties) interrupt.
