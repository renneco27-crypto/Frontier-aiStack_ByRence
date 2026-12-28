# Cross-Panel Bridge & Feature-to-Feature Morphing

This reference extends Pillar 4 (`ui-morphing-engine.md`) from single-component state switches to **multi-panel, scroll-connected choreography**—where an element from Panel `N` physically survives the panel boundary, travels through shared screen space, and transmutes into a hero or functional feature of Panel `N+1`.

The motion primitives below were reverse-engineered directly from millisecond contact-sheet inspections of real 30 fps product reels (`ge6r11`, `tou6z0`, `uwpmu3`).

---

## 1. The Anti-Disappearance Law (Relay-Baton Scroll Bridge Architecture)

Standard scrolling sites feel disconnected because every section uses `overflow: hidden` and fades elements out at the border, then fades unrelated elements in on the next screen.

The **Relay-Baton Architecture** forbids orphan transitions:
1. Mount one lightweight overlay host `#bridge-stage` pinned to the viewport (`position: fixed; inset: 0; pointer-events: none; z-index: 40; transform-style: preserve-3d;`).
2. Before crossing from **Panel N** to **Panel N+1**, select at least one **baton element** (a dial, indicator dot, mascot, CTA button, compass pole, or card rim).
3. Sample its exact start rectangle (`Panel N` anchor) and target rectangle (`Panel N+1` anchor) with `getBoundingClientRect()`.
4. Scrub one continuous `0 -> 1` progress value (`t`) so the baton translates, rotates, re-rounds, or changes material across the seam—then hands off to the real interactive element once settled.

```
[ Panel N ]                        #bridge-stage (fixed overlay)                [ Panel N+1 ]
  +------------------+                (t = 0.0 -> 1.0)                         +------------------+
  |  (Dial / Dot /   |  ===>  [ Persistent Actor: FLIP x/y/scale,      ===>    |  Slanted Plane / |
  |   Horse / Rim)   |          radius, clip-path, fill, 3D tilt ]             |  Lantern / Card  |
  +------------------+                                                         +------------------+
   Anchor A sampled            Exit-blur old inner text (0.0–0.25)              Anchor B receives
   (real DOM hidden)           Swap / enter target UI (0.70–1.00)               exact handoff
```

> [!IMPORTANT]
> **Always hide only the *resting* anchors during `0 < t < 1` (`opacity: 0`), never unmount them.**
> Keeping both anchors in document flow guarantees accurate responsive geometry when the user resizes the viewport or scrolls backward.

---

## 2. Container-to-3D-Plane Surface Expansion (`ge6r11` · `6620ms → 7020ms`)

Instead of wiping a prompt input pill or dial off-screen and fading in a new section, expand **that exact container** into the tilted 3D floor/surface of the next scene:

1. **Exit inner chrome fast** (`0% → 25%`, ~`120ms`): Apply `opacity: 0; filter: blur(6px);` to the pill's text/icon so characters never stretch or wrap.
2. **Expand & tilt the shell continuously** (`0% → 100%`, ~`480ms`, `cubic-bezier(0.22, 1, 0.36, 1)`): Interpolate `width`, `height`, explicit pixel `border-radius`, `box-shadow`, and `transform: perspective(1000px) rotateX(...) rotateZ(...) scale(...)` together.
3. **Fade target canvas layer late** (`70% → 100%`, last `30%` of the move): Bring in the dotted grid, editorial headline, or next panel content only once the expanded surface already owns the viewport.

```css
.plane-morph-shell {
  position: relative;
  overflow: hidden;
  transform-origin: center center;
  will-change: width, height, border-radius, transform, box-shadow;
  transition:
    width 480ms cubic-bezier(0.22, 1, 0.36, 1),
    height 480ms cubic-bezier(0.22, 1, 0.36, 1),
    border-radius 480ms cubic-bezier(0.22, 1, 0.36, 1),
    transform 480ms cubic-bezier(0.22, 1, 0.36, 1),
    box-shadow 480ms cubic-bezier(0.22, 1, 0.36, 1);
}

.plane-morph-shell.expanded {
  transform: perspective(1000px) rotateX(46deg) rotateZ(-4deg) scale(1.18);
  box-shadow: 0 50px 100px -24px rgba(0, 0, 0, 0.38);
}

.plane-morph-inner-source {
  transition: opacity 120ms ease-in, filter 120ms ease-in;
}
.plane-morph-shell.expanded .plane-morph-inner-source {
  opacity: 0;
  filter: blur(6px);
}

.plane-morph-inner-target {
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 180ms ease-out 330ms; /* final ~30% of 480ms */
}
.plane-morph-shell.expanded .plane-morph-inner-target {
  opacity: 1;
}
```

### Depth-of-Field (DoF) Blur Dissolve (`ge6r11` · `2820ms → 3030ms`)
When two scenes share **no** geometric silhouette (e.g., scattered comment bubbles handing off to a sharp tilted prompt pill), never use a flat linear cross-fade. Pair opacity drop with progressive Gaussian blur (`240–320ms`, `ease-in`):
- Outgoing scene: `opacity: 1 -> 0` + `filter: blur(0px) -> blur(12px)`.
- Incoming hero object: snaps in crisp (`filter: blur(0px)`) at `~75%` of the dissolve with slight 3D tilt/scale settle.

---

## 3. The Polygon Vertex-Count Invariant (`clip-path` Shape Morphing)

Companion law to Pillar 4's **Pixel Border-Radius Invariant (`r = h / 2`)**:

> [!IMPORTANT]
> **To interpolate `clip-path: polygon(...)` smoothly between two shapes (e.g., a horizontal panel edge morphing into a slanted `68°` diagonal split, or a dial flattening into a backdrop slab), both polygons MUST contain the exact same number of vertices listed in the same clockwise winding order.**

If state A has 4 vertices and state B has 6 vertices, CSS snaps instantly instead of tweening. Degenerate collinear points are valid and let rectangles morph cleanly into chamfered or slanted shapes:

```javascript
// Clockwise 4-vertex polygons (percentages)
const POLY_DIAL_SLAB = [
  [25, 100], [75, 100], [75, 100], [25, 100] // collapsed bottom band / semi-circle proxy
];
const POLY_SLANTED_RIGHT = [
  [63, 0],   [100, 0],  [100, 100], [44, 100] // Panel 2 slanted off-white plane
];

function lerpPolygon(polyA, polyB, t) {
  const ease = 1 - Math.pow(1 - Math.max(0, Math.min(1, t)), 3);
  const pts = polyA.map(([ax, ay], i) => {
    const [bx, by] = polyB[i];
    return `${(ax + (bx - ax) * ease).toFixed(2)}% ${(ay + (by - ay) * ease).toFixed(2)}%`;
  });
  return `polygon(${pts.join(', ')})`;
}
```

---

## 4. `1-to-N` Split & `N-to-1` Convergence Morphs

### A. Indicator Dots → Full Interactive Cards / Lanterns Inflation
When turning compact timeline markers (e.g., three `16px` circles) into three tall feature objects (`260px` silk lanterns or cards):
1. Translate each dot upward from its sampled timeline `(x, y)` center toward its target slot along a gentle ease-out arc while **stretching a vertical suspension line** (`scaleY: 0 -> 1`, `transform-origin: top center`) from `y = 0` down to meet the circle.
2. Inflate the shell using explicit pixel dimensions (`16px × 16px, r: 8px` → `260px × 320px, r: 120px`) staggered `50–80ms` apart left-to-right.
3. Fade the inner foil graphic / label in only after the container crosses `~65%` of its target width.

### B. Radial Pole Ejection (`180°` Split Into Dual Comparison Cards)
For circular compasses, dials, or wheels introducing a contrasting pair:
1. Rotate the wheel until the active opposing pair aligns along the target split vector (`180°` apart).
2. Slice the backdrop panel along the needle line using **Pillar 2's Dual-Polygon Katana Slice**.
3. Detach the two opposite pole nodes into `#bridge-stage`, translate them outward on opposing vectors (`(-dx, +dy)` and `(+dx, -dy)`), and inflate both circular markers into matching square comparison cards (`r = h / 2 -> r = 20px`).

---

## 5. Reverse-Engineered Reel Primitives (`tou6z0` & `uwpmu3`)

### A. Telemetry Rig → Mosaic Quantization → Shatter (`tou6z0` · `400ms → 1660ms`)
1. Wrap each character in an individual `<span>` with a `1px` amber corner-bracket frame and live coordinate micro-label (`x / y`).
2. Bend glyphs onto a gentle arc and draw dashed SVG Bezier trajectory connectors linking neighboring centers.
3. Ramp a progressive mosaic pixelation step (low-res offscreen `<canvas>` downsample or stepped SVG `feMorphology`/`feConvolveMatrix` look) before bursting fragments radially outward.

### B. Seed-to-Voxel Icon Reveal (`tou6z0` · `6300ms → 7770ms`)
Never cross-fade plain text straight into a detailed illustration or logo:
1. Apply a short horizontal scanline shear (`~100ms`).
2. Hard-cut to a **tiny blurred low-res silhouette seed** (e.g., `12×12` block silhouette) anchored dead center at `50% / 50%`.
3. Resolve that seed into an **isometric perspective wireframe tile grid** (`rotateX/rotateZ`, cells containing subtle `×` or dot glyphs) while zooming `scale: 0.7 -> 1.8`.
4. Snap the wireframe into the final lit halftone or foil icon.

### C. Anchor-Locked Rapid Montage (`tou6z0` · `22900ms → 24720ms`)
Hold the hero brand mark **100% stationary at `50% / 50%`** (`z-index: 20`) while swapping high-contrast background scenes every `120–160ms` underneath a shared vignette or curved CRT barrel mask.

### D. Bezel-Pinned Dynamic Island Spring (`uwpmu3` · `148000ms → 152200ms`)
For expandable top-bar pills, command bars, or live widgets:
- Pin the top edge flush to the viewport bezel (`position: fixed; top: 0; left: 50%; transform: translateX(-50%);`).
- Animate only `width`, `height`, `border-bottom-left-radius`, and `border-bottom-right-radius` (`overflow: hidden`) on a crisp damped spring (`~280–340ms`, `cubic-bezier(0.32, 0.72, 0, 1)` or spring `stiffness: 380, damping: 32, mass: 0.9`).
- Delay internal widget controls by **`60–90ms`** with `opacity: 0 -> 1`, `filter: blur(4px) -> blur(0px)`, and `translateY(-8px -> 0)` so the shell lands *before* text sharpens.

---

## 6. Millisecond Contact-Sheet Audit Workflow (`ffmpeg`)

Whenever reverse-engineering a reference video into a skill, avoid coarse screenshots that only show "before" and "after" states. Use adaptive sampling + dense sub-windows:

1. **Adaptive overview pass**: Choose `fps` inversely with duration (`~2 fps` for clips `≤ 15s`, `~1 fps` for `15–45s`, `~0.15 fps` for `> 120s`) to map where every scene change happens.
2. **Dense mid-morph pass (`70–105ms` per frame)**: Once a morph window `[start_ms, end_ms]` is located, extract 12–15 consecutive frames covering **25% / 50% / 75%** through the transition:
   ```bash
   ffmpeg -y -hide_banner -loglevel error \
     -ss 5.900 -i input.mp4 -t 1.200 \
     -vf "fps=12.5,scale=350:-1" frames/f_%04d.jpg
   ```
3. **Label every tile** with exact `ms` offset (`F01 5900ms (5.900s)`) in a dark contact-sheet grid so you can verify exact shell expansion, exit-blur duration, vertex changes, and child stagger delay before authoring CSS/JS.
