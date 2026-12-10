# V10.2 — Real circuit geometry

- Corrected the Red Bull Ring (Spielberg) centerline to match the real circuit outline.
- Replaced the approximate hand-drawn coordinates for Bahrain, Miami, Montreal, Zandvoort, Mexico City and Lusail with sampled geographic centerlines from the public `bacinger/f1-circuits` GeoJSON dataset.
- Kept Yas Marina's existing GeoJSON-derived centerline.
- Replaced the fictional Classic Loop with Suzuka, another real circuit, so the menu no longer contains that fictional placeholder.
- Preserved the existing Three.js architecture, race logic, AI, cameras, pit systems, elevations, and expanded 2D circuit map.

Note: centerlines are sampled game data calibrated to nominal lap lengths, not surveyed engineering/CAD geometry. Existing pit lane paths and elevation profiles still use the game's generated/estimated systems.
