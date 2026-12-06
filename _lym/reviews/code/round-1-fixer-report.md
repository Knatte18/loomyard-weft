---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: The proposed removal sat in the go-driver start subtest only; it now sits at the top of requireStartRefusal, so the llm-driver start also has its stamp removed and its stamp check can fail. Three self-check lenses raised the llm gap.
  - id: F2
    disposition: fixed
---

## Changes

- F1, `internal/loomcli/smoke_prebootstrap_integration_test.go` (`requireStartRefusal`): removes the hub build stamp with `os.Remove`, failing with `t.Fatalf` on error, before `loom start` runs.
  The stamp check at the end of the helper keeps its comment and again proves that start reconciled the hub before reed Up refused.
  Commits `939ca05e1` and `c395508e6`.
- F1, `_lym/landing/summary.md`: "without dropping an assertion" now reads "keeping every assertion able to fail"; `lym loom validate-description` is ok.
- F2, same helper: after the `ok:false` check, asserts the output contains `not-a-mouse-value`; reed's `invalid mouse value %q` message (`internal/reedengine/mouse.go:22`) prints it.
- Red-check of `TestLoomFailedReedUpRefuses` (tier 1): with the `hubgeom.ReconcileBeforeLoad` call at `internal/loomcli/cli.go:300` disabled, the resume subtest, the go-driver start subtest and the llm-driver start subtest failed on the missing stamp.
  The call was restored; `git diff` showed only the test change.
  The test was checked in its first form, before the removal moved into the helper; the moved form passes and uses the same removal.

## Self-check

- fix-code-correctness, LOW: llm-driver stamp check could not fail — fixed differently by moving the removal into the helper.
- fix-consistency, LOW: same finding — merged with the one above.
- fix-affected-set, LOW: same finding — merged with the one above.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
