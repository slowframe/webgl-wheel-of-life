# WebGL Wheel of Life

A single-file browser app that renders an animated Bhavachakra (Wheel of Life) using WebGL fragment shaders. No build step, no dependencies, no server — open the HTML file and go.

**Work in progress.** The six realm wedges and nidana rim are implemented, but several elements needed to complete a traditional Bhavachakra are not yet drawn: the three poisons at the hub (pig, snake, bird), the inner ring showing the two karmic paths (light and dark), and the outer figure of Yama (the Lord of Death) holding the wheel.

---

## Demo

Open `index.html` in a modern browser.

No camera or interaction required. The wheel animates continuously via `requestAnimationFrame`.

---

## Features

- Full-screen WebGL rendering via two layered fragment shader passes
- Six realms rendered as animated wedges: Hell, Hungry Ghosts, Animals, Humans, Jealous Gods, Gods
- Each realm has a distinct palette, texture algorithm, and pulse rhythm
- Nidana rim band with 12 dividing spokes in dull gold
- Tibetan script Nidana labels (first syllable of each of the 12 nidanas) overlaid via SVG
- Deep indigo background with cyan aurora glow around the outer rim
- All animation driven by a single `uTime` uniform — no CPU-side per-frame computation
- Fully responsive — fills viewport, handles resize

---

## How It Works

### Pipeline Overview

```
requestAnimationFrame → BG pass (FS_BG) → Wheel pass (FS_WHEEL, alpha blended) → SVG overlay (Nidana labels)
```

### 1. Render Loop

`requestAnimationFrame` drives a continuous draw loop. Each frame computes `uTime` as elapsed seconds since page load and uploads it to both shader programs. Canvas dimensions are uploaded as `uRes` for aspect-correct coordinate math.

### 2. Background Pass

`FS_BG` renders a full-screen quad with a gradient from black at the bottom to deep indigo at the top. An aspect-corrected distance from the wheel center drives three layered effects: a cyan aurora bloom just outside the outer rim, a dark blue halo pressed against the rim, and an outer vignette that fades to near-black.

### 3. Wheel Pass

`FS_WHEEL` renders the wheel disc on a second full-screen quad drawn with alpha blending over the background. Per-fragment logic:

1. Compute aspect-correct polar coordinates centered at `vec2(0.0, 0.06)` (wheel slightly above canvas center).
2. Determine which realm wedge — if any — the fragment falls in. Each realm occupies exactly 1/6 of the circle (60°). Angular membership is computed with a wrap-safe `mod` pattern to avoid PI boundary artifacts.
3. Composite realm colors and the disc base in order using `mix`, then apply the nidana rim band and spokes on top.

### 4. Noise Primitives

All procedural texture in the wheel uses a three-level hierarchy built from a single `hash(vec2)` function:
- `noise(p)` — smooth value noise via bilinear interpolation of hashed cell corners
- `fbm(p)` — five-octave fractional Brownian motion built on `noise`

### 5. Nidana Rim and Spokes

A gold-colored band (`R` to `R + 0.042`) separates the wheel from the background. Twelve evenly-spaced radial spokes divide the band into cells matching the 12 nidanas. Spoke positions are computed with a `mod(angle + TAU, PI/6)` pattern so all spokes are equidistant from both sides without PI wrap issues.

### 6. Tibetan Label Overlay

After each resize and on initial load, `syncNidana()` places 12 SVG `<text>` elements at the radial midpoint of the nidana band. Each element is translated to its angular position and rotated so the character top points inward toward the wheel center. Font size is computed relative to band width. The SVG uses `pointer-events: none` and sits above the canvas in the stacking order.

---

## Realm Textures

| Realm | Position | Palette | Texture Algorithm |
|---|---|---|---|
| Hell | Bottom center | Black-red → orange → searing yellow | Radially-stretched FBM veins; two vein layers at different frequencies; dual sine pulse |
| Hungry Ghosts | Bottom-left | Desaturated gray-purple | Cartesian FBM blob composite (three octaves); hollow slow pulse |
| Animals | Bottom-right | Dark ochre-earth | Double-pass domain warp (coarse + fine); sickly catchlight and bone glint |
| Humans | Left | Warm brown-amber | Animated Voronoi cells (F2−F1 edge distance); slow upward drift |
| Jealous Gods | 2 o'clock | Near-black → steel blue → electric cyan | Radial × angular standing wave interference + diagonal wave; sharp electric-cyan flare on peaks |
| Gods | 12 o'clock | Deep violet → luminous white-violet | Sparse twinkling star field (20% cell density, per-star twinkle phase); FBM shimmer base |

---

## Requirements

Any modern browser with support for:
- WebGL (`getContext('webgl')`)
- `requestAnimationFrame`

Noto Serif Tibetan is loaded from Google Fonts at runtime. The wheel renders correctly without it — labels fall back to serif.

---

## License

MIT

---

## Notes for Modification

### Each realm wedge uses the same angular membership pattern — keep it consistent

Every wedge computes membership as:
```glsl
float diff = angle - center;
diff = mod(diff + PI, TAU) - PI;  // wrap to [-PI, PI]
float inWedge = step(abs(diff), wedgeHalf) * inWheel;
```
The `mod(diff + PI, TAU) - PI` pattern is load-bearing. The naïve `diff = angle - center` approach produces a discontinuity at the `atan` branch cut (±PI), where wedges that straddle that angle appear to split. If you add a new wedge or move an existing one, use this same wrap pattern.

### The spoke `mod` pattern avoids a different PI artifact

Spokes use `mod(angle + TAU, PI/6)` rather than a raw modulo on `angle`. If you use `mod(angle, PI/6)` directly, the spoke at angle 0 (3 o'clock) shifts by half its width because `atan` returns values in `(-PI, PI]` and the raw modulo of a negative angle is negative. The `+ TAU` offset normalizes all angles to positive before the modulo, keeping all 12 spokes symmetric.

### `uRes` and aspect correction must match between the two shaders

Both `FS_BG` and `FS_WHEEL` independently compute aspect-corrected distance from the wheel center. If you change the wheel center offset (`vec2(0.0, 0.06)`) in one shader, update it in the other — and update the matching JavaScript constant in `syncNidana()` (`cy = H * (0.5 - 0.06)`). Mismatches will produce a visible seam between the aurora glow in `FS_BG` and the wheel edge in `FS_WHEEL`.

### Hell bleeds outside the wheel edge intentionally

A small emissive glow extends past `rimOuter` in the hell direction:
```glsl
float hellGlow = inHell * smoothstep(R + 0.05, R, dist) * (1.0 - wheelEdge);
col += vec3(0.4, 0.08, 0.0) * hellGlow * 0.6;
alpha = max(alpha, hellGlow * 0.5);
```
This makes the wheel feel lit from within at the bottom. If you change the hell wedge center angle, move this glow calculation to match.
