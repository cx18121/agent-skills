---
name: doc-style
description: Render a styled standalone HTML document (with print-to-PDF CSS) for study guides, reports, memos, or one-pagers.
---

# Document Styling Layer

Produce a standalone HTML document using the shared stylesheet in [`assets/base.css`](assets/base.css).

## 1. Inline the base stylesheet

Read [`assets/base.css`](assets/base.css) and inline it inside `<style>` so the output works offline as a single file. Reuse its tokens and component classes rather than adding competing styles.

Done when `assets/base.css` is read and inlined verbatim.

## 2. Structure for calm readability

- **Content and whitespace carry hierarchy:** Open directly with `<h1>` and `.subtitle` with zero decorative chrome. Use open prose, subtle left rules, and hairline divider rows instead of stacked bordered boxes; reserve `.callout` for rare load-bearing takeaways.
- **Navigation & toggle:** Add a sticky `<nav class="toc">` when the document has `>= 4` `<h2>` sections, and a single `.doc-tools` expand/collapse toggle when collapsible blocks exist.
- **Semantic typography:** Reserve `<code>` for literal code/identifiers; format formulas and numbers with `.math` / `.eq-block` (load KaTeX from CDN only for heavy math).
- **Restrained visuals & interactives:** Use HTML/CSS flex/grid for text-in-box diagrams so containers auto-size and never clip; use inline SVG for plots, curves, and geometry with neutral ink/grays, at most one primary accent (`--accent`, `--accent-soft`), `>= 13px` labels, and labels isolated from plotted data regions so dynamic lines never collide with text. Add `.interactive` controls only when manipulating a parameter space or state transition clarifies cause and effect.
- **Offload tertiary detail:** Place supporting context, caveats, and tangents in collapsible `<details class="aside">` rows.

Done when the layout is uncluttered, formulas use `.math`, and every visual label is legible and non-overlapping.

## 3. Deliver and verify

Write the HTML file and open it in Helium:

```bash
open -a Helium <path-to-file.html>
```

Done when the standalone HTML opens cleanly in Helium with working controls, zero external CSS dependencies, and clean `@media print` output.
