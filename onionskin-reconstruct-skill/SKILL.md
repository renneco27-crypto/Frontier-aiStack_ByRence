---
name: onionskin-reconstruct
description: "Reconstruct a website/UI screenshot or mockup into clean semantic HTML/CSS using exact font family, weight, size, tracking, color tokens, and layout boxes — NOT pixel-by-pixel vector/CSS tracing. Direct-crops complex images (compasses, dials, illustrations, photos) instead of recreating them, embeds offline WOFF2 fonts, scales native artboard stages with GPU transform for mobile fidelity, and verifies alignment via Difference Onion-Skin + offline 360px mobile checks."
version: 1.0.0
---

# Onion-Skin UI Reconstruction Skill

Use this skill whenever recreating a design mockup, preview HTML, or screenshot into real, editable HTML/CSS.

---

## Core Rule: Structural Reconstruction, NOT Pixel-by-Pixel Tracing

**Do NOT** try to recreate a website pixel-by-pixel or chase a `0.00` raster diff by turning UI into fragile hacks or tracing illustrations in SVG. Instead, match the **structural design tokens**:

1. **Exact Typography:** Font family, weight (`400`–`900`), cap-height/size, line-height, tracking (`letter-spacing`), and horizontal width ratio.
2. **Exact Colors & Surfaces:** Background hexes, accent reds/golds, border colors, and soft radial glows sampled directly from the reference.
3. **Exact Box Geometry:** Container `left/top/width/height`, alignment, border-radius, padding, and gap between text and icons/arrows.
4. **Copy/Crop Complex Images Directly:** Never recreate illustrations, dials, brass compasses, textured cards, lanterns, or photos with synthetic `<svg>` or CSS shapes. **Just crop them straight from the source image** with clean edges and natural shadows intact.

---

## Why Onion-Skin Reconstruction Breaks (Lessons Learned)

These are the exact failure modes that break onion-skin rebuilds — avoid every single one:

| Failure Mode | What Goes Wrong | Rule to Prevent It |
| :--- | :--- | :--- |
| **1. Recreating complex art (dial / compass)** | Synthetic `<svg>` dials or hand-tuned ellipses drift, clip bezels, lose natural shadows, and never cancel cleanly. | **Copy/crop directly** from the reference image (`p1_dial.png`, `p4_compass.png`). Never rebuild artwork in SVG/CSS. |
| **2. Aggressive color-keying around subjects** | Removing neutral/bright pixels near an illustration eats the rider's face, highlights, thin ink lines, or shadows. | Keep the entire background-bounded art panel intact whenever no live UI overlaps it. Only erase regions behind real DOM text. |
| **3. Baked-in text bleeding into crops** | Cropping an image that still contains old text/arrows leaves **double text** (`DIDD YOU`, `Partner: Dogg`, `20277`) under or beside live HTML. | Inspect every crop on a high-contrast background (`#28785a` teal) and wipe/inpaint 100% of old text pixels before layering live HTML. |
| **4. External CDN fonts in standalone HTML** | Offline mobile HTML viewers block `fonts.googleapis.com`, falling back to thin system `Roboto` — ruining font weight, width, and readability. | **Base64-embed Latin WOFF2 `@font-face` rules** directly inside standalone `.html` files. Verify `document.fonts.check(...)` with `offline: true`. |
| **5. `cqw` / fluid `font-size` on mobile (`360px`)** | Scaling a `1920px` artboard down via `calc(100cqw / 1920)` shrinks `font-size` to `~4px`. Mobile WebViews clamp small text to `8–10px`, causing buttons to wrap (`Check my / date`) and paragraphs to crash into artwork. | Render each artboard at its **native design resolution** (`1920px`, `720px`, `1288px`) inside `.artboard-stage` and scale uniformly with GPU `transform: scale(var(--scale))`. |
| **6. Relative flow drift** | Putting a heading, subtitle, body, and CTA button in a single margin-stacked column means a `6px` height delta in the display font pushes every sibling below it off target. | Measure exact element `y` positions and verify each block's bounding box independently — never let display-font leading shift unrelated UI divs. |
| **7. Desktop-only QA** | Checking only `1920px` desktop misses offline font fallbacks, button wrapping, and HUD occlusion on phones. | Always run a **two-viewport audit**: (a) native `1:1` Difference Onion-Skin, and (b) **`360px` offline mobile** (`offline=True`, `is_mobile=True`). |
| **8. Occluded overlap sheets** | Drawing dark label pills *inside* the top-left of thumbnails hides logos/headers (`LUCKDAY`, `What is feng shui?`). | Put column labels (`1. Reconstructed`, `2. 50% Onion-Skin`, `3. Difference Cancel`) in a **separate header strip above** every thumbnail. |

---

## Standard Workflow

### 1. Inventory Every Element (Text vs. Copy/Crop Image)
List every panel element and classify it strictly into two buckets:
- **Live HTML/CSS:** Headings, eyebrows, body paragraphs, nav links, stats, forms, inputs, pills, buttons, dividers, simple geometric shapes (solid circles, straight slant lines, rounded card frames).
- **Direct Image Crop (`assets/*.png` or `.webp`):** Illustrations, characters/faces, lanterns, dials, compasses, red silk textures, photos.

### 2. Sample Exact Tokens
Measure from the source image (via Python + PIL/NumPy):
- Hex colors for backgrounds, text, accents, borders, and glows.
- Bounding boxes `(x0, y0, x1, y1)` for each text block, button, and cropped image.
- Match **font family + weight + cap-height + tracking** (do not confuse em-box `font-size` with rendered glyph height).

### 3. Build Clean Semantic HTML + Native-Stage CSS
- Keep all text selectable, semantic (`<h1>`, `<h2>`, `<p>`, `<nav>`, `<form>`, `<button>`, `<a>`), and crisp.
- For fixed-artboard previews that must look identical on both desktop and `360px` phones, wrap each panel in:
  ```css
  .artboard {
    position: relative;
    inline-size: 100%;
    aspect-ratio: var(--native-w) / var(--native-h);
    overflow: clip;
  }
  .artboard-stage {
    position: absolute;
    inset-block-start: 0;
    inset-inline-start: 0;
    width: calc(var(--native-w) * 1px);
    height: calc(var(--native-h) * 1px);
    transform-origin: 0 0;
    transform: scale(var(--scale, 1));
  }
  ```
- For standalone single-file `.html` exports, inline CSS, images (`data:image/webp;base64,...`), and Latin WOFF2 fonts (`data:font/woff2;base64,...`).
- Keep any onion-skin toggle HUD **collapsed by default** in a small corner pill so it never covers footer text or mobile controls.

### 4. Verify with Onion-Skin + Offline Mobile Check
1. **Desktop `1:1` Onion-Skin Sheet:** Generate 3 side-by-side columns (**Reconstructed**, **50% Onion-Skin Overlap**, **Difference Cancel `|Ref - HTML|`**) with labels placed **above** thumbnails.
2. **Focus on words & divs, not noise:** Check that headings, body lines, button boxes, form borders, and cropped images line up cleanly with zero doubled text, zero cut-off faces/bezels, and zero clipped headers.
3. **Offline `360px` Mobile Render:** Load the standalone HTML in headless Chromium with `offline=True`, `viewport={width: 360, height: 800}`, confirm `document.fonts.check(...)` is `true` for every embedded font, and inspect the rendered PNGs for button wrapping or text collisions.
