# Editable PowerPoint (`.pptx`)

Build native 16:9 PowerPoint decks via `uv run --with python-pptx` using the shared `doc-style` visual system.

## Palette & Typography

Match `assets/base.css` exactly:
- **Canvas:** `#FFFFFF` (subtle fill `#F7F8FA`, hairline border `#E4E4E7`)
- **Ink:** `#18181B` primary, `#52525B` secondary, `#8E8E93` muted
- **Accent:** `#2563EB` primary (`#EFF6FF` soft tint)
- **Type:** `Inter` or `Helvetica Neue` (`Menlo` / `JetBrains Mono` for code). Slide titles `28–36pt` bold, body `16–20pt`, captions/numbers `12–13pt`.

## Layout Rules

- **Canvas:** Widescreen 16:9 (`13.333 in × 7.5 in`), outer margins `>= 0.7 in` (`x` from `0.7"` to `12.63"`, `y` from `0.6"` to `6.85"`).
- **Whitespace over density:** One core idea per slide, `<= 4–5` short bullets or a clean 2-column split (`content + visual`). Never stack decorative card boxes.
- **Prevent text clipping:** Set `word_wrap = True` on every text frame, leave generous vertical buffer (`>= 0.25 in` between sibling boxes), and avoid placing text boxes over shapes without explicit padding.
- **Figures:** Render complex plots/diagrams as high-DPI PNGs (`>= 200 DPI`) with transparent or `#FFFFFF` backgrounds and embed via `slide.shapes.add_picture()` preserving aspect ratio.
- **Slide numbers:** Quiet bottom-right `12pt` `#8E8E93` number; skip on the title slide.

## Verification

- If `soffice` (LibreOffice) is installed: convert to PDF (`soffice --headless --convert-to pdf <file.pptx>`), rasterize with `pdftoppm -png -r 150`, and visually inspect every slide PNG for overflow, clipping, or overlap before delivering.
- If `soffice` is unavailable: verify the `.pptx` opens cleanly via `python-pptx` round-trip check (slide count, non-empty frames, bounding-box overlap check in Python) and report that rendered slide inspection was skipped.
