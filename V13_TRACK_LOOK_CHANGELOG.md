# V13 — per-circuit look & feel

Every circuit now has its own environment preset in `js/themes.js`. Edit one entry to restyle a track.

## What each theme controls
- **Ground**: grass, lush, dry grass, sand, dunes (marram tufts) or city paving. Large-scale colour patches stop the texture tiling.
- **Vegetation**: mix of pine (two-tier), broadleaf, cypress, palm and shrub. Rows/density per track; the deep scatter is clumped into woods and clearings.
- **Sky / fog / sun / ambient light / exposure**, e.g. hazy desert light, overcast Spa and Silverstone, crisp Mexico City.
- **Kerbs** in themed colours (green/yellow Interlagos, orange Zandvoort, red/yellow Barcelona, etc.).
- **Run-off**: themed colours; **gravel traps** around slow corners on Monza, Spa, Barcelona, Hungaroring, Spielberg, Suzuka and Zandvoort.
- **Sea horizon** on coastal circuits (Monaco, Singapore, Baku, Jeddah, Yas Marina, Miami, Montreal, Zandvoort).
- **Mountain ranges** (two hazed ridgelines, optional snow) for Spa, Spielberg, Barcelona, Hungaroring, Monaco, Las Vegas, Mexico City and Suzuka.
- **Distant city skylines** for Interlagos, Melbourne, Singapore, Las Vegas, Shanghai, Jeddah, Yas Marina, Miami, Montreal, Mexico City and Lusail.
- **Landmarks**: Ferris wheel (Suzuka), observation tower (Austin), sphere (Las Vegas), flame-style towers (Baku), moored yachts (Monaco).

## Street circuits
- Rebuilt city blocks: one textured box per building (shuttered Riviera, arched old-town, glass towers, neon), two rows deep, merged per material.
  Draw calls dropped from 450–1,281 to 180–306.
- City paving instead of grass verges; merged concrete street barriers; street palms/trees on the pavement.

## Fixes
- Start/finish chequered strip was rotated wrongly on some tracks (diagonal band across the grass). Fixed.

## Files
- New: `js/themes.js` (presets), `js/scenery.js` (builders).
- Changed: `js/track.js`, `js/terrain.js`, `js/game.js` (sky/fog/light from theme, longer view distance).
