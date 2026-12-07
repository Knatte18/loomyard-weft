---
dispositions:
  - id: F1
    disposition: fixed
---

# Fixer report, code review round 1

## Changes

- **F1** (commit `1c44ffa65`): `ScopeGuard`'s renamed loop in `internal/planglyph/scope.go` now skips a pair when each side is covered on its own, by its file or by its glyph's unit.
  The contract line, the loop's inline comment and the change description in `_lym/landing/summary.md` state that rule.
  No test added: the finding is not a coverage gap.

`lym gate test ./internal/planglyph` passed in tier0 with no failures, and `lym loom validate-description` and `lym loom lint-comments` reported ok.

## Self-check

No fork reported a finding (fix-code-correctness, fix-consistency, fix-proposal, fix-affected-set).

## Disputed

## Deferred

## Rulings
