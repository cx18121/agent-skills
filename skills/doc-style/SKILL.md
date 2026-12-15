---
name: doc-style
description: Render a styled standalone HTML document, slide deck, poster, PDF, `.pptx`, or `.docx` using the shared visual system.
---

# Document Styling Layer

Produce a styled artifact using the shared visual system in [`assets/base.css`](assets/base.css).

## 1. Choose the output format

- **Scrolling HTML / PDF (default):** Read and inline [`assets/base.css`](assets/base.css) inside `<style>` so the HTML works offline as a single file (study guides, reports, memos, resumes).
- **HTML slide deck:** Also inline [`assets/slides.css`](assets/slides.css) (16:9 `.slide` sections, keyboard `←`/`→` navigation, `16in × 9in` print export).
- **Poster or fixed-page sheet:** Also inline [`assets/sheet.css`](assets/sheet.css) (multi-column `.sheet-grid`; override `--sheet-width`/`--sheet-height`/`--sheet-cols` and `@page` size as needed).
- **Editable `.pptx` deck:** Load [`references/pptx.md`](references/pptx.md) and skip Steps 2–3 below.
- **Editable `.docx` document:** Load [`references/docx.md`](references/docx.md) and skip Steps 2–3 below.

Reuse the stylesheet's tokens and component classes rather than adding competing styles.

Done when the matching format's assets or reference are read in full.

## 2. Structure for calm readability

- **Content and whitespace carry hierarchy:** Open directly with `<h1>` and `.subtitle` with zero decorative chrome. Use open prose, subtle left rules, and hairline divider rows instead of stacked bordered boxes; reserve `.callout` for rare load-bearing takeaways.
- **Navigation & toggle:** For scrolling docs with `>= 4` `<h2>` sections, add a sticky `<nav class="toc">`. When collapsible blocks exist, add a single `.doc-tools` expand/collapse toggle.
- **Semantic typography:** Reserve `<code>` for literal code/identifiers; format formulas and numbers with `.math` / `.eq-block` (load KaTeX from CDN only for heavy math).
- **Restrained visuals & interactives:** Use HTML/CSS flex/grid for text-in-box diagrams so containers auto-size and never clip; use inline SVG for plots, curves, and geometry with neutral ink/grays, at most one primary accent (`--accent`, `--accent-soft`), `>= 13px` labels, and labels isolated from plotted data regions so dynamic lines never collide with text. Add `.interactive` controls only when manipulating a parameter space or state transition clarifies cause and effect.
- **Offload tertiary detail:** Place supporting context, caveats, and tangents in collapsible `<details class="aside">` rows.

Done when the layout is uncluttered, formulas use `.math`, and every visual label is legible and non-overlapping.

## 3. Deliver and verify

Write the HTML file and open it in Helium:

```bash
open -a Helium <path-to-file.html>
```

For fixed-page posters, slides, or complex custom diagrams, verify rendered output with a browser screenshot (and check column fill/overflow on fixed sheets) before delivering.

Done when the standalone HTML opens cleanly in Helium with working controls, zero external CSS dependencies, no clipping or overflow, and clean `@media print` output.
