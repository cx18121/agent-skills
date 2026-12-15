---
name: arena
description: Spawn N parallel candidates across models on the same task, pick the strongest base against a rubric, and graft the best ideas from losing candidates into it. Use for /arena or non-trivial designs where one attempt could lock in the wrong shape.
disable-model-invocation: true
---

# Arena

Track phases with `todo` (Frame, Fan out, Cross-judge, Pick, Graft, Verify) before launching candidates.

## 1. Frame

Every candidate receives the same prompt, so the prompt is the contract.

1. State the exact artifact each candidate is producing.
2. Write a 3-to-6-criterion rubric for what success looks like on this task. Keep the rubric for judging in steps 3 and 4; candidates only see the task.
3. Choose 2 to 3 runners from distinct allowed model families in your active `model_policy` (for example `claude-code/claude-opus-5-5`, `openai-codex/gpt-6.2-sol`, and `google-vertex/gemini-4-neon`). Repeat one model only when the work is generation-bound rather than judgment-sensitive.
4. Give each candidate an isolated output path (a separate Git worktree when editing a repo, otherwise `/tmp/arena-<slug>/candidate-<n>/`).

## 2. Fan out

Spawn all N candidates in one turn using `spawn_agent` with a shared `wave` name so completions arrive together. Give each candidate the task, shared grounding paths, its isolated output path, and instructions to return the artifact plus a brief rationale of alternatives considered and rejected.

If a candidate fails or drops out, proceed with N-1 and note the dropout.

## 3. Cross-judge

Once the candidate wave settles, spawn one read-only `reviewer` subagent from a **different model family than the parent session**. Pass it the rubric and candidate output paths (labeled neutrally, without model names) to score each candidate criterion by criterion and recommend a base.

## 4. Pick a base

Read every candidate end to end before deciding. Score each against the rubric criterion by criterion and compare with the cross-judge's verdict. Agreement confirms the pick; disagreement signals bias or an ambiguous rubric—read both rationales before deciding.

Favor the base a future maintainer can extend most easily without breaking invariants. When two feel tied, pick the cleaner seam or smaller surface.

## 5. Graft

Walk each losing candidate for 1 to 2 ideas worth porting into the base. Fold each graft coherently under one mental model rather than pasting mechanically.

- If candidates converged on one shape, note the consensus and skip grafting.
- If candidates wildly diverged, the task framing was under-specified; reframe and re-run rather than averaging incompatible designs.

## 6. Verify

Verify the synthesized artifact empirically against real execution or checks. If verification reveals a flaw the arena missed, either step 1 was under-specified or a losing candidate already solved it—fix the root cause rather than papering over it.

## Output

Return the synthesized artifact plus a brief synthesis note: chosen base and why, cross-judge verdict, grafted ideas with source candidates, what was rejected, any dropouts or convergence, and empirical verification results.
