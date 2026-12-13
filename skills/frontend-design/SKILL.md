---
name: frontend-design
description: Guidance for distinctive, intentional visual and interaction design when building new UI or reshaping an existing one. Covers aesthetic direction, typography, structural hierarchy, interaction craft, and UI copy.
---

# Frontend Design

Make deliberate, opinionated design choices grounded in the product's actual domain and content. When working inside an existing app or design system, extend and refine its established visual language rather than inventing a clashing identity. When building a new surface, prototype, or redesign, commit to a cohesive aesthetic direction instead of generic defaults.

## Anti-cliché calibration

AI-generated UI clusters around five default looks that appear regardless of subject matter:

1. Warm cream (`#F4F1EA`) with a high-contrast serif display and terracotta accent (`#D97757`).
2. Near-black background with a single bright acid-green or vermilion accent.
3. Broadsheet layouts with hairline rules, zero border-radius, and dense newspaper columns.
4. Identical rounded SaaS cards with one uniform border-radius, the same soft grey shadow (`rgba(0,0,0,.1)`), and decorative gradient washes.
5. Template chrome: tracked-out ALL-CAPS eyebrow labels above every heading, middle-dot meta strings (`A · B · C`), `WORD — fragment` labels, monospace for small data labels, and `→` appended to button and link text.

Follow the brief whenever it asks for any of these. Where an axis is unconstrained, spend that freedom on choices rooted in the real product instead of these defaults.

## Typography and structure

- Let typography carry the personality. Use one typeface family or two clearly distinct ones, with an intentional type scale, weights, and spacing. Keep body line lengths under 80 characters, with slightly more line-height for serifs.
- Avoid generated-page typographic tells: accenting a single word in a headline with italics or a second color, ALL-CAPS labels, and unnecessary eyebrow labels above content.
- Treat visual structure as information, not decoration. Borders, dividers, outlines, labels, and numbering (`01 / 02 / 03`) should encode real hierarchy or sequence; cut them when they do not.
- For landing or hero surfaces, open with the most characteristic artifact of the product (a headline, live demo, image, or interactive moment) rather than defaulting to a big stat card with gradient accents.

## Interaction craft and restraint

- Spend boldness in one place. Make one element memorable, keep everything around it quiet and disciplined, and remove decoration that does not serve the user's task.
- Sweat physical details: generous hit targets, optical alignment over naive geometric centering, concentric border radii on nested containers, visible keyboard focus, responsive layouts down to mobile, accessible contrast, and reduced-motion support.
- Optimize for low perceived latency: respond immediately to user actions (optimistic UI or clear pending/loading states) and make hover, active, disabled, empty, and error states explicit.
- Use non-user-triggered motion sparingly—one orchestrated entrance beats fade-and-slide-up on every section and hover lifts on every card. User-triggered motion should clarify what changed.
- Self-critique empirically: take screenshots of the rendered result when tools allow and cut anything that looks cluttered or templated.

## UI copy

- Words are interface structure, not filler. Name controls and concepts in the user's language, not internal system terms ("Notifications", not "Webhook config").
- Use active voice and keep action names consistent across the whole flow ("Publish" produces "Published", not "Submit" -> "Success").
- Treat empty and error states as concrete direction, not apology or mood. State what happened and how to fix it plainly.
