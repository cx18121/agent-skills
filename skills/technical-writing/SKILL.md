---
name: technical-writing
description: Write or improve technical blog posts, project write-ups, essays, RFCs, READMEs, and developer documentation from source material.
disable-model-invocation: true
---

# Technical writing

Help another engineer follow the reasoning, judge the evidence, or complete a task on the first read.

## 1. Establish the brief, mode, and sources

Identify the audience, the question or task the piece serves, and the primary sources (code, commits, results, author notes). For repo-backed work, confirm the branch or version before citing it. Read user-provided reference posts for style only—they are never evidence about this project.

Pick **one mode** before drafting. Split and link rather than mixing modes in one document:

- **Essay / Write-up:** Argue a technical question or engineering account (problem, constraints, approaches tried, concrete failures, results, limits). Voice and opinion belong here.
- **Explanation / RFC:** One bounded topic—context, design decisions, tradeoffs, and alternatives. Opinion is allowed here.
- **Tutorial:** Learning by doing. State what the reader will build; every step produces a visible result. Keep explanation to one clause and a link.
- **How-to:** Steps to a goal for a competent reader. Action only, allow forks, name the guide by the task.
- **Reference:** Dry, complete, accurate lookup facts mirroring the structure of the system. No opinion or narrative.

For narratives or essays, read [references/examples.md](references/examples.md) when choosing structure and [references/prose-patterns.md](references/prose-patterns.md) before drafting or revising.

## 2. Draft or revise

- **New piece:** Find the central question or task and select only the mechanisms, examples, and results that serve it. A repo inventory is source material, not an outline. If a missing fact would change the piece, ask; otherwise write the narrower account the sources support. Write the title and summary last.
- **Existing piece:** Read the whole draft first and compare claims against sources. Fix gaps in structure or reasoning before polishing sentences, and preserve deliberate voice and working passages.

## 3. Craft by mode

- **Narratives, essays, and RFCs:** Explain why each key decision was necessary and what followed, with enough mechanism to judge it. Include concrete failures and negative results when the sources have them, and bound conclusions to the workload tested. Keep precise technical vocabulary and explain unfamiliar terms instead of flattening them.
- **Procedures (tutorials and how-tos):** Address the reader as `you` in present tense. Write steps as direct commands with one instruction per sentence. Put the condition or warning before the step it guards. Never use `simply`, `easy`, or `quickly`.
- **All modes:** Use real symbol, file, flag, and command names. Be specific (`a column rename fails the build`, not `schema changes can cause issues`). Format code in code font and UI elements in bold.

## 4. Ground every claim

Use supplied drafts, code, logs, and author answers as the factual basis. Never invent experiments, incidents, motivations, or rejected alternatives. Keep claim status explicit:

- Observation vs explanation of why it happened.
- Proposed design vs implemented feature.
- Target vs measured result.
- Hypothetical illustration vs real incident.

## 5. Final pass

Apply `plain-writing` (and [references/prose-patterns.md](references/prose-patterns.md) for essays/write-ups), then re-check every changed claim against its source. Done when the reasoning or procedure holds on a single read, every claim matches its source, and any unresolved factual gap is flagged in your reply to the user (never leaked into the document).
