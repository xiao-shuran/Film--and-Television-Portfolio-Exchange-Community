---
name: poster-to-animated-pptx
description: Decompose a flat graphic design, poster, e-commerce image, slide screenshot, or infographic into a clean full-bleed background plus individual single-object transparent PNG assets (one part per image) using image generation, with unrestricted aspect ratios matching the source or user request. Includes pixel-tight alpha trimming, anti-cloning guidance for visually similar objects, optional ZIP/SVG/manifest packaging, and side-by-side composited mockup verification. Use whenever the user asks to split/layer a poster or image into parts, extract individual transparent elements, or rebuild a graphic design as layered editable assets.
allowed-tools: image_gen execute_bash view_file
file_names:
    - SKILL.md
---
# Poster Layer Decomposition

Decompose a flat design image (poster, e-commerce graphic, infographic, or screenshot) into a clean full-bleed background plus individual single-object transparent PNG layers, optionally package them with a `manifest.json` / ZIP / layered SVG, and verify quality with a distortion-free composited mockup comparison.

## When to Use

- The user uploads a poster, product graphic, slide screenshot, or infographic and asks to split every visual component and text element.
- The user wants an image generation model to separate an existing design into a clean background plus individual transparent PNG assets (one part per image).
- The user asks to break down composite cards into reusable blank frames, headers, body boxes, and standalone photos.
- The user asks to package extracted design assets into a ZIP archive, rebuild them as a layered SVG, or preview them via a composited mockup.

## Steps

### 1. Structural & Text Audit

Inspect the uploaded design directly and inventory every element from back to front before generating any assets:

- Determine the **canvas aspect ratio**: **no fixed ratio limit** — default to the source image's exact native aspect ratio (`1:1`, `3:4`, `4:5`, `9:16`, `16:9`, or any custom ratio requested by the user). Never force `16:9` or `1920x1080`.
- Group elements into logical tiers (background and surface textures, header/branding, main visual/products, secondary decorations, banners/pills/badges, native text).
- Transcribe every visible text string verbatim.
- Identify composite elements that should be decomposed further (blank card header bar, blank card body box, standalone photos, editable text).

### 2. Clean Background & Cohesive Layer Extraction

Use `image_gen` with the original image in `image_references` and matching aspect ratio (or the user's requested ratio):

- **Background Layer**: Remove all foreground text, logos, cards, icons, banners, products, and shadows from removed objects. Keep only the base texture, watermarks, tabletop surface, and frame lines.
- **Full-Bleed Check**: Inspect all four corners (e.g., 24x24 pixel regions). If the generated background contains an outer white or black border margin, crop inward using Python/PIL until all four corners sample pure background texture/color, then upscale cleanly to the target canvas resolution while preserving aspect ratio.
- **Foreground Separation**: Extract foreground elements with a **true transparent PNG background** (explicitly specify `true transparent PNG background, no solid or checkerboard fill`).

### 3. Single-Part Decomposition (One Object per Image)

Generate **one image per object** (never combine two separate objects into a sprite sheet):

- Separate decorative icons, left/right accents, brand marks, empty geometric frames/rings, central pills, individual cards, individual product units, and individual fruits/props.
- **Anti-Cloning Rule (Visually Similar Multi-Objects)**: When a poster contains multiple instances of the same or similar object (e.g., several bowls of the same dish, multiple cups, fruits, or repeated badges), explicitly describe each instance's **unique angle, perspective, orientation, position, crop reconstruction, and distinguishing visual cues** (e.g., topping arrangement, stem direction, label presence/absence, tilt, foreground vs. blurred background depth) in the prompt so the image generation model does **not** clone the hero object's pose.
- For composite cards, decompose into reusable blanks and media:
  - One blank header bar (text removed).
  - One blank body panel (text and photo removed).
  - Each photo isolated cleanly as a standalone rounded-rectangle PNG with transparent corners.
- Record all visible text as editable native text items rather than raster cutouts (avoid letting the image model redraw text).

### 4. Asset Packaging & Manifest (Optional)

- **Directory Structure**: Organize outputs cleanly (`source/`, `assets/bg.png`, `assets/raw/`, `assets/cut/`, `manifest.json`, `text_inventory.txt`, `qa/report.md`).
- **Manifest**: Store canvas dimensions (`w`, `h`, unrestricted ratio), element list sorted by `z`-order (`id`, `kind`, `src`, `bbox`, `orig_size`, `aspect_ratio`, `keep_ratio`), and verbatim text inventory.
- **Layered SVG**: Build a semantic `<svg>` using `<g data-name="...">` layers, native `<text>` nodes, vector shapes/gradients, and base64-embedded cropped raster assets. Validate XML with `xml.etree.ElementTree`.
- **ZIP Archive**: Bundle folders plus `text_inventory.txt` for direct download.

### 5. Pixel-Tight Alpha Trimming

Before placing or measuring any transparent PNG, verify it has a real RGBA alpha channel and trim empty margins using a real alpha threshold (`alpha > 25` to `30`, typically `alpha_thresh=28, pad=2`) rather than `PIL.Image.getbbox()`. AI-generated PNGs frequently contain faint `alpha = 1..19` shadow pixels along canvas edges that cause `getbbox()` to fail and shrink visible artwork unexpectedly.

### 6. Distortion-Free Compositing Preview & Visual Verification

Never deliver extracted assets without visually verifying them:

1. **Asset Contact Sheet**: Render all extracted assets (background + every trimmed PNG) on a checkerboard grid (`qa/preview_assets_grid.png`) and inspect via `view_file` to verify clean transparency, sharp edges, zero stray artifacts, and strict one-object-per-image granularity.
2. **Composited Mockup & Side-by-Side Comparison**: When requested or checking layout fidelity, reassemble the background, trimmed PNGs (strictly locking native aspect ratio `keep_ratio=True`), native shapes, and native text at the source canvas ratio, adding subtle soft contact shadows under tabletop objects when helpful, and compare side-by-side against the original image.
3. **Fix & Re-Verify**: If any part looks cloned, clipped, stretched, or has a white/black border or overlap, regenerate or adjust that specific part, re-trim, and re-inspect before delivering.

## Gotchas

- **Faint alpha halo breaks `getbbox()`**: Always threshold alpha (`arr[:, :, 3] > 28`) when computing tight crop boxes.
- **Forcing 16:9 distorts square/vertical posters**: Always match the source image's aspect ratio (or the user's explicit ratio) with no fixed aspect ratio restriction.
- **Object cloning on repeated items**: When splitting multiple similar products (e.g., 4 bowls or 3 pears), omitting unique angle/detail descriptions causes the model to copy the hero object's pose.
- **Stretching assets causes distortion**: Keep `keep_ratio=True` for every logo, product, icon, photo, or text asset.
- **White/black margins on generated backgrounds**: Always check all four corner 24x24 pixel regions to confirm true full-bleed coverage.
