---
name: correct
description: Find recurring agent mistakes in a repo and eliminate each class at the highest deterministic level (architecture, types, lints whose errors name the fix, or behavioral checks), proving each check fails on a real past mistake. Use for /correct.
disable-model-invocation: true
---

# Correct

Find the mistakes agents keep repeating in this repo and change the repo so the next agent cannot make them.

Assume every contributor is an agent that sees only the files it opened, copies the nearest example, and takes the shortest path that compiles. Design the repo so a change that looks right from one file is right for the whole repo.

## Find the mistake classes

Read recent commits, reverts, PR review comments, agent instruction files, and comments that explain workarounds. Group the mistakes into classes. A class counts once it has happened twice.

## Fix each class at the highest level that works

1. **Eliminate it with architecture.** Give each piece of state one owner and each task one supported way. Hide internals so the wrong import fails. Replace hand-synced lists with one source of truth. Delete old ways and dead code an agent would copy.
2. **Enforce it with types or lints.** Make invalid states unrepresentable in types. If bad code still compiles, add a lint or CI check whose error message names the file, type, or function to use instead. If the pattern is already widespread in legacy code, ratchet so CI fails only when a change adds new occurrences.
3. **Check observable behavior.** When static checks cannot express the invariant, use a focused behavioral check that fails when behavior breaks and survives internal refactors.
4. **Write prose rules last**, only for judgment calls that cannot be enforced mechanically.

## Fix and prove

Fix the highest-frequency classes first, one focused change each. Prove every new check fails on a real past mistake (never accept a vacuously true check). Run the same command locally and in CI. Any inline exception requires a concrete reason and approval.

**Reply:** each mistake class with its evidence, the enforcement level picked, why a higher level did not work, and the proof that the check catches a real past mistake.
