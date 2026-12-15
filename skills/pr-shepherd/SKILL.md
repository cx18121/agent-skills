---
name: pr-shepherd
description: Fix CI failures, merge conflicts, and unresolved PR review threads (bots or humans) on an open GitHub PR.
---

# PR Shepherd

Bring an open pull request's code and checks to a clean, passing state in one verified push.

## 1. Snapshot the PR

Reuse the `/watch-pr` snapshot when present. Otherwise inspect the current branch's PR (or supplied PR number/URL):
- Check `mergeable`, `reviewDecision`, and `statusCheckRollup` via `gh pr view`.
- Query unresolved inline `reviewThreads` (`id`, `isResolved`, `isOutdated`, `path`, `line`, `comments`) via `gh api graphql`—`gh pr view --comments` omits inline resolution state.

Done when merge status, every check state, and every unresolved review thread are accounted for.

## 2. Gate on pending checks

If any check run or status context (CI job or automated review bot) is still pending, queued, or in progress, stop here and report which checks are still running (or suggest `/watch-pr`).

## 3. Triage in priority order

Resolve earlier categories first when they invalidate later ones:

1. **Merge conflicts (`CONFLICTING`):** Rebase or merge the base branch cleanly, verify locally, push, and stop for fresh checks.
2. **Failing checks:** Fetch failed logs (`gh run view <id> --log-failed` or check `detailsUrl`) and identify the local command that reproduces each failure.
3. **Unresolved review threads and `CHANGES_REQUESTED` reviews:** Treat every comment—especially from automated review bots—as a **hypothesis**. Read the surrounding code and classify each thread:
   - **Valid:** real defect, broken edge case, missing validation, or clear improvement → fix in code.
   - **Decline:** false positive, nitpick, speculative abstraction, or defensive bloat → leave code untouched and note why.
   - **Escalate:** architectural change, product policy decision, or contradictory human feedback → stop and ask the user before changing behavior.

Done when every failing check has a reproduced root cause and every unresolved thread is classified (`valid`, `decline`, or `escalate`).

## 4. Batch, verify locally, push once

Apply all validated fixes together. Reproduce and verify every fix locally with the CI-equivalent commands (format, lint, typecheck, and affected tests) before committing so CI confirms a known-good head.

Commit all fixes in one commit and push once.

Done when local checks pass, the commit is pushed, and you report: what was fixed, what was declined (with why), any escalations, and which local checks passed.
