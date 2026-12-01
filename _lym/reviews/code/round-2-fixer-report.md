---
dispositions:
  - id: F2
    disposition: fixed
---

## Changes

- F2 (commit 18c2d61de): deleted the one-line `DeriveWarpName` delegate from `internal/fabricengine/clone.go`.
  `cloneflow.go` now calls `fabriccore.DeriveWarpName`, and the four test sites in package `fabricengine_test` do the same.
  `warpbinding_clone_integration_test.go` and `livestate_verbs_test.go` gained the `fabriccore` import.
  `lym loom fmt` changed nothing further, `go vet ./internal/fabricengine` is clean, and `lym gate test ./internal/fabricengine ./internal/fabriccore` at tier0 passed with no failures.
- No test was added or changed in its assertions, so no red-check applies.
  The core's `TestDeriveWarpName` still covers the rule.
- F1 is `decision`-class and sits with the parent: not fixed, disputed or deferred here.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

All four forks returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
