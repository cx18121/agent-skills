---
name: study-guide
description: Build a study guide or conceptual walkthrough to learn or refresh a course, lecture set, paper, or exam topic.
---

# Study Guide

Build a tight, active study guide optimized for fast comprehension and problem transfer.

## 1. Read sources and calibrate

Read every provided source in full. Set two inputs before writing (infer or ask once if unclear):
- **Mode:** **from-zero** (motivate every concept from scratch without dumbing down) or **refresher** (tighter, focused on core mechanics, distinctions, and traps).
- **Pilot:** For multi-lecture or large guides, build **one representative topic first**, confirm format and depth, then build the rest.

Done when all sources are read in full, mode is set, and multi-lecture guides have an approved single-topic pilot.

## 2. Build each topic as a learning loop

For multi-topic guides, open with a brief structural overview showing how the topics interact as one system (causal loop, data flow, or decision branches)—skip any linear restatement of the section headings.

For each topic:

1. **Why it exists:** Open with the concrete problem or naive approach that breaks without this concept.
2. **How it works:** Build intuition before formalism and define every new term or symbol on first use. Ground explanations in the course's own figures and examples first (reusing or redrawing key slide diagrams) whenever a picture clarifies structure.
3. **Worked trace:** Walk through a concrete numerical example (starting from the course's own worked examples when present), stating where every number comes from and why each operation is chosen. For the single hardest mechanism per unit/lecture, step through the state or figure progressively one step at a time.
4. **Traps & recognition:** Name the key mistakes people make and how to recognize when this method applies over a similar one.
5. **Active check:** Follow with 1–2 click-to-reveal questions testing a real distinction, failure mode, or non-identical transfer problem. Add a lightweight interactive slider or step-through in HTML when exploring a parameter space or state transition clarifies cause and effect.

Done when every topic has motivation, zero unexplained terms or numbers, a justified worked trace, traps, and a non-trivial check.

## 3. Contrast, interleave, and prune

- Add a **contrast table** wherever two concepts or methods are easily confused.
- End with **3–5 unlabeled, interleaved questions** across topics to test method selection.
- Offload formal proofs and edge cases into collapsible details rows.
- **Information density principle:** Every element—sentence, diagram, or question—must carry information the reader cannot already see. Cut anything redundant with the headings, UI affordances, or adjacent prose, keeping total length manageable for the study window.

Done when confusable concepts are contrasted, mixed checks exist, and every element earns its space.

## 4. Render via `doc-style`

Load `doc-style` to produce the standalone HTML document and open it in Helium, unless plain Markdown was requested.

Done when all source material is covered accurately and opened in Helium.
