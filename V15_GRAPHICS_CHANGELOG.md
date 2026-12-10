# V15 — graphics overhaul

Built on v14; gameplay is unchanged. New file `js/graphics.js`; edits in `track.js`, `terrain.js`, `scenery.js`, `car.js` and `game.js`.

## Lighting
- **Real-time sun shadows** from cars, trees, buildings, grandstands and barriers. The shadow box follows the camera and is texel-snapped, so edges don't shimmer.
- **Image-based lighting:** the sky is turned into a light probe, so every surface picks up the sky's colour, and car paint reflects the real sky and clouds.
- A lower sun angle with a per-circuit direction gives longer, more readable shadows.

## Sky and weather
- **Procedural sky shader:** colour gradient from the circuit theme, sun disc and haze, drifting volumetric-looking clouds. Overcast circuits (Spa, Silverstone) get more cloud.
- Rain thickens and darkens the clouds, greys the light and rebuilds the light probe. When the rain stops, the sky clears again.
- **Wet track:** asphalt, kerbs, lines, run-off and the pit lane darken and turn glossy with the track's wetness, so they reflect the sky.

## Surfaces
- **PBR asphalt:** 512 px aggregate texture with normal and roughness maps (stones, tar seams, repairs, stains).
- **Rubbered-in racing line** that follows the line the cars actually drive.
- **Kerbs** with a ridged normal map and worn paint.
- **Mowing stripes** on grass circuits (world-space, two directions).
- **Trees** sway in the wind and have ambient-occlusion shading.
- **Ultra:** ~20,000 trackside grass tufts.

## Post-processing (High / Ultra)
- HDR render with 4× MSAA → bloom (sun, lights) → ACES tone mapping → colour grade (contrast, saturation, rain tint), vignette, fine film grain.
- **Speed blur** at the screen edges at high speed (chase and onboard cameras).

## Quality settings (race setup → Graphics)
| | Low | High | Ultra |
|---|---|---|---|
| Shadows | off | 2048 px | 4096 px, wider |
| Post-processing | off | on | on, stronger speed blur |
| Grass tufts | – | – | on |
| Resolution cap | 1.0 | 1.35 | 1.6 |

- Phones and tablets start on Low the first time.
- **Adaptive resolution:** if the frame rate drops below ~42 fps, the render resolution steps down (to 70 % at most), and steps back up when there's headroom.
