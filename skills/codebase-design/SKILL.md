---
name: codebase-design
description: Deep-module design vocabulary. Use when designing module interfaces, choosing seams, or refactoring shallow layers.
---

# Codebase Design

Design **deep modules** that put substantial behavior behind a small interface at a clean seam, testable through that interface. Aim for leverage for callers, locality for maintainers, and natural testability.

## Vocabulary

Use these terms when they sharpen a design distinction. Existing project language still wins when it names the real concept.

- **Module.** Anything with an interface and an implementation (function, class, package, or slice).
- **Interface.** Everything a caller must know to use the module correctly, including types, invariants, ordering constraints, error modes, configuration, and performance. Do not reduce this to just type signatures.
- **Implementation.** The internal body behind the interface.
- **Depth.** Leverage at the interface, measured by how much behavior callers and tests exercise per unit of interface they must learn (not line-count ratio). A shallow module exposes nearly as much complexity as it hides.
- **Seam.** The location where a module's interface lives and where behavior can be altered or substituted without editing callers. Prefer "seam" or "interface" over overloaded "boundary".
- **Adapter.** A concrete implementation filling the slot at a seam.
- **Leverage and locality.** Depth gives callers more capability per concept learned (leverage) and keeps bugs, knowledge, and verification concentrated in one owner (locality).

## Principles

- **Depth belongs to the interface.** Internals may be composed of small, composable parts behind private seams without leaking them to callers.
- **Boundary discipline.** Parse untyped external data at the seam into domain types that make illegal states unrepresentable, then trust those types inside.
- **Run the deletion test.** Imagine deleting the module. If complexity vanishes, it was a shallow pass-through. If complexity reappears across N callers, it earns its keep.
- **The interface is the test surface.** Callers and tests cross the same seam. Needing to reach past the interface to test internals signals the wrong shape.
- **Variation earns a seam.** Introduce an abstraction when callers need a stable contract, tests need a real replacement point, or more than one real adapter exists. Never build a seam for a hypothetical future adapter.

## Designing for testability

1. **Inject only real substitution points.** Pass external or non-deterministic dependencies (gateways, clocks, clients) through the interface only when callers or tests genuinely need to swap them, not as speculative DI bags.
2. **Return values instead of mutating shared state.** Pure results simplify both callers and assertions.
3. **Keep the surface small.** Fewer methods and parameters mean simpler callers and fewer brittle tests.

## Finding and comparing design work

Start from real pain rather than architecture ceremony: policy repeated across callers, shallow pass-throughs, orchestration files owning unrelated decisions, changes scattering across files, and tests poking internals. Rank candidates by caller burden removed and knowledge localized, using real call sites, defects, and change history as evidence.

For local choices, inspect actual callers and recommend directly. For meaningful interface choices, compare materially different shapes with realistic caller usage, invariants, and tradeoffs—preferring the shape where each piece of state has one owner, each task has one way to do it, and callers need to know least—and stop once further comparison will not change the choice.

For dependency categories, seam discipline, and replace-don't-layer testing, read [DEEPENING.md](DEEPENING.md).
