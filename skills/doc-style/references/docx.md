# Editable Word / Google Docs (`.docx`)

Build native editable `.docx` documents via `uv run --with python-docx` using the shared `doc-style` visual system.

## Palette & Typography

Match `assets/base.css` exactly:
- **Ink:** `#18181B` body/headings, `#52525B` muted/captions
- **Accent:** `#2563EB` (soft callout tint `#F7F8FA`, hairline rules `#E4E4E7`)
- **Type:** `Inter` or `Helvetica Neue` (`Menlo` for code). Title `24pt` bold, `Heading 1` `16pt` bold (`space_before = 18pt`, `space_after = 6pt`, `keep_with_next = True`), `Heading 2` `13pt` semibold, body `10.5pt` with `1.35` line spacing and `6pt` paragraph spacing.

## Layout Rules

- **Page:** US Letter (`8.5 × 11 in`), margins `0.85 in` all around.
- **Real styles:** Use native Word heading and list styles (never fake headings with bold body paragraphs) so Google Docs and Word outlines work automatically.
- **Tables:** Full content width, bold header row with bottom `1.5pt` `#18181B` border, light `#E4E4E7` horizontal row dividers, no vertical grid lines, generous cell padding (`80–120 dxa`).
- **Callouts:** Single-cell table with `#F7F8FA` shading, `2.5pt` `#2563EB` left border only, and `120–160 dxa` inner padding—use sparingly (at most once per major section).
- **Figures:** Embed high-DPI PNGs (`>= 200 DPI`) sized to `<= 6.5 in` width with a muted italic caption underneath (`keep_with_next = True` on the image paragraph).

## Verification

- If `soffice` (LibreOffice) is installed: convert to PDF (`soffice --headless --convert-to pdf <file.docx>`), rasterize with `pdftoppm -png -r 150`, and inspect rendered pages for awkward page breaks or clipped tables.
- If `soffice` is unavailable: verify the `.docx` opens cleanly via `python-docx` round-trip check and report that rendered page inspection was skipped.
