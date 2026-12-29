---
name: onionskin-reconstruct
description: "Reconstruct a website/UI screenshot or mockup into a rock-solid, truly responsive Flexbox/Grid HTML/CSS website using exact font family, weight, size, tracking, color tokens, and layout hierarchy — NOT fragile position:absolute pixel-by-pixel tracing or transform:scale() posters. Direct-crops complex images (compasses, dials, illustrations, photos) with strict zero-text-leak verification, embeds offline WOFF2 fonts, uses padding-driven buttons, and audits 360px mobile + 135% large-text accessibility + 1440px desktop for zero overlaps."
version: 1.1.0
---

# Responsive UI Reconstruction Skill (Tokens + Direct Crops, Never Fragile Pixel Tracing)

Use this skill whenever recreating a design mockup, preview HTML, or screenshot into a real, editable, **mobile-responsive** HTML/CSS website.

---

## Core Rule: True Responsive Flexbox/Grid + Exact Design Tokens (NEVER Pixel-by-Pixel `position: absolute`)

**NEVER** build a website as a `position: absolute` pixel-coordinate poster or shrink a `1920px` fixed artboard with `transform: scale(...)`. On real phones (especially Android WebViews with `115%`–`135%` system font scaling), absolute-positioned text blocks grow and crash straight into neighboring headings, buttons, and images.

Instead, recreate the design structurally using:
1. **Normal Document Flow (Flexbox + CSS Grid + `gap`):** Every heading, subtitle, body paragraph, button, form, and footer column lives in normal flow so text can scale up `135%+` without EVER colliding.
2. **Exact Typography & Color Tokens:** Match the exact font family, weight (`400`–`900`), tracking, line-height, background hexes, accents, and ambient glows — scaled fluidly with `clamp()`.
3. **Padding-Driven Buttons & Pills:** NEVER give buttons or pills a hardcoded `width` and `height`. Always use `padding`, `min-height`, and `inline-flex` so text never overflows or wraps awkwardly outside its box.
4. **Copy/Crop Complex Images Directly:** Never recreate illustrations, dials, brass compasses, textured cards, lanterns, or photos with synthetic `<svg>` or CSS shapes. **Crop them straight from the source image**, keep subjects/faces 100% intact, and scrub **100% of leftover background text pixels** from every crop.

---

## Failure Modes That Break Mobile & Reconstruction (Hard Bans)

| Failure Mode | What Breaks on Real Phones | Mandatory Fix |
| :--- | :--- | :--- |
| **1. `position: absolute` text stacks + `transform: scale()`** | Android system text scaling enlarges text inside fixed coordinates, crashing `HORSE?` into subtitles, `Get 2027's` into body text, and clipping headers off the right edge. | Use **Flexbox/Grid normal flow** + `clamp()` typography + `@media (max-width: 900px)` / `(max-width: 640px)` stacking breakpoints. |
| **2. Fixed `width`/`height` on buttons** | Text overflows or wraps outside the red/white pill when fonts render slightly wider or larger. | Always size buttons with `padding` (e.g. `14px 24px`), `white-space: nowrap`, and `flex-shrink: 0` on icons. |
| **3. Leftover text pixels inside image crops** | Cropping lanterns or overlays whose bounding boxes overlap old headlines leaves ghost letters (`CH`, `TE`, `DIDD`, `20277`) behind live HTML text. | Wipe strict non-subject corridors below/around images and run an automated pixel leak check (`leaks == 0`) + teal-background visual QA on every cropped PNG. |
| **4. Recreating complex artwork (dial / compass)** | Synthetic `<svg>` dials or hand-drawn shapes look fake and lose original texture/lighting. | **Direct-crop** complex artwork straight from the reference image. |
| **5. Aggressive color-keying around faces/subjects** | Stripping bright/neutral pixels near an illustration eats the subject's face or ink outline. | Keep intact rectangular/rounded art panels whenever no live UI overlaps them; when cutting out a subject, flood-fill ONLY exterior background and retain connected foreground components. |
| **6. External CDN fonts in standalone HTML** | Offline mobile HTML viewers block `fonts.googleapis.com` and fall back to thin system `Roboto`. | **Base64-embed Latin WOFF2 `@font-face` rules** directly inside standalone `.html` files and verify `document.fonts.check(...)` with `offline: true`. |
| **7. `loading="lazy"` on inline data-URI images** | Inline `data:image/webp;base64,...` images marked `loading="lazy"` can fail to decode in full-page screenshots or WebViews. | Never put `loading="lazy"` on inline base64 images. |
| **8. Grid/Flex column axis traps** | A `flex: 1 1 160px` input flips to `160px` TALL when switching to `flex-direction: column` on mobile; grid children without `min-inline-size: 0` blow out `360px` containers under large text. | Always set `min-inline-size: 0` on grid/flex children and reset `flex: 0 0 auto` on stacked mobile inputs. |

---

## Standard Workflow

### 1. Inventory Elements (Live Responsive Flow vs. Direct Image Crop)
- **Live HTML/CSS:** Navbar, headings, subtitles, paragraphs, stats, forms, inputs, pills, buttons, timelines, link columns, copyright bar.
- **Scalable Edge-to-Edge Display Wordmarks:** For giant full-width graphic wordmarks (`HORSE`, footer `LUCKDAY`) that must span `100%` width without ever clipping at `360px`, render them in a responsive `<svg viewBox="...">` using the embedded WOFF2 font (with an accessible `<h1>` / `aria-label`).
- **Direct Image Crops (`assets_clean/*.png`):** Characters/illustrations, dials, brass compasses, lanterns, textured cards, photos.

### 2. Clean & Verify Every Asset Crop First
- Inspect every cropped PNG on a high-contrast teal background (`#236e55`).
- Run a script asserting **zero leftover text pixels** in every crop where live HTML will sit nearby.

### 3. Build Responsive Layout + Offline Standalone Bundle
- Embed Latin WOFF2 fonts (`@font-face` base64) and WebP data URIs (`quality=92`) directly in standalone `.html` outputs.
- Keep the page completely clean — do not leave floating debug HUDs (`Inspect`) blocking the hero or footer in production exports.

### 4. Automated 4-Viewport + `135%` Large-Text QA Audit
Run headless Chromium (`offline=True`) across **all 4 conditions**:
1. `360×800` Mobile (`100%`)
2. `360×800` Mobile (**`135%` Android large-text stress test**)
3. `768×1024` Tablet
4. `1440×900` Desktop

Assert **0 issues** on every viewport:
- `document.documentElement.scrollWidth <= document.documentElement.clientWidth` (zero horizontal overflow)
- Zero button text overflow (`btn.scrollWidth <= btn.clientWidth`)
- Zero text clipped outside viewport (`left >= 0`, `right <= innerWidth`)
- Zero text-vs-text or text-vs-image bounding-box collisions
- All embedded fonts loaded (`document.fonts.check(...) === true`) and all `<img>` elements decoded (`naturalWidth > 0`)
- Visually inspect rendered mobile and desktop screenshots before finishing.
