# webgl-wheel-of-life

Animated Bhavachakra (Wheel of Life) rendered with WebGL fragment shaders. Single HTML file, no build step, no dependencies.

## Commands

No automated tests — browser-only app. Open `index.html` directly in a browser to run the app. No build step, no server, no dependencies (Google Fonts loads Noto Serif Tibetan at runtime for the nidana labels).

## Architecture

Everything lives in a single file: `index.html`. CSS, HTML, and JS are all inline. Two GLSL fragment shaders and a small JS render loop.

### Render pipeline (per frame)

```
requestAnimationFrame → clear → BG pass (FS_BG, opaque) → Wheel pass (FS_WHEEL, alpha blend) → SVG Nidana overlay (DOM, static per resize)
```

1. **BG pass** — `FS_BG` draws a full-screen quad: black-to-indigo vertical gradient + vignette + aspect-correct aurora/halo/outer-dark rings centered on the wheel position.
2. **Wheel pass** — `FS_WHEEL` draws the wheel disc over the background with `SRC_ALPHA / ONE_MINUS_SRC_ALPHA` blending. Per-fragment: compute polar coords centered at `vec2(0.0, 0.06) * aspect`, evaluate wedge membership for each of the six realms, composite with `mix`, apply nidana rim/spokes, soft edge.
3. **Realm wedges** — six wedges of 60° each. Angular membership: `diff = mod(angle - center + PI, TAU) - PI`, then `step(abs(diff), wedgeHalf)`. This wrap pattern is load-bearing — do not use raw subtraction.
4. **Spoke positions** — `mod(angle + TAU, PI/6)` normalizes all angles to positive before modulo so all 12 spokes are symmetric around the branch cut at ±PI.
5. **Nidana overlay** — `syncNidana()` runs on load and resize. Places 12 SVG `<text>` elements at radial midpoint of the rim band, each rotated so its top faces the wheel center. Geometry constants must match the shader: center offset `(0.5 - 0.06)`, outer radius `R = 0.36`, rim width `0.042`.

### Key design constraints (do not violate)

- **Wheel center offset must match in both shaders and JS**: `vec2(0.0, 0.06)` in `FS_BG` and `FS_WHEEL`; `cy = H * (0.5 - 0.06)` in `syncNidana`. Mismatches cause a visible seam between the aurora glow and the wheel edge.
- **Wedge angular membership uses the `mod` wrap pattern**: `mod(diff + PI, TAU) - PI` on the angle difference. Raw `angle - center` breaks at the ±PI branch cut for wedges that straddle it.
- **Spokes use `mod(angle + TAU, PI/6)`**: not `mod(angle, PI/6)`. The TAU offset keeps all angles positive so the modulo is symmetric.
- **Hell bleeds outside `rimOuter` intentionally**: the emissive glow past the wheel edge (`hellGlow`) is a design choice, not a bug.
