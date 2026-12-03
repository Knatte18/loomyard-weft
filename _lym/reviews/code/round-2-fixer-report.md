---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1, commit `44e7d2e18`: item 6 of `contracts/stencils/darn/darn-fragment-make-change-gated.md` and `contracts/stencils/darn/darn-fragment-make-change.md` now tells the writer to check the comments it changed before each commit.
  The check is `lym loom lint-comments --base <the merge base of HEAD with the parent tip>`, described in words since neither fragment has a marker that renders the base.
- F1: the Code-Burler-Fix writer's commit rule is the `FixScopeSource` text of `fixScopeRules` in `internal/burlerengine/prompt.go`, not `burler-step-fix.md`, which carries it through the `fix_scope_rules` marker.
  It gained the same sentence, so the overlay branch, which runs no git, is unchanged.
- F1: `_lym/landing/summary.md` no longer says no writer stencil was changed; `lym loom validate-description` passes.
- `lym gate test` over `internal/burlerengine`, `contracts/stencils` and `internal/darnengine` passed at tier0.
  No test was added or changed, so there is nothing to red-check.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set, LOW, weaver batch writer stencil does not name `lint-comments`: no change.
  The weaver writer runs each card's gate itself, in its own session, so a comment finding reaches it before any commit and costs no rejected attempt, which is the premise of F1.
  The fork left open whether the batch gate lints comments; the writer sees the result either way.
- fix-affected-set, LOW, the `FixScopeSource` sentence reaches every source-scope burler row: no change.
  The sentence says to lint the comments the fixer changed, so it holds for any such row and breaks nothing; the fork names no case where it is wrong.

## Disputed

None.

## Deferred

None.

## Rulings

None.
