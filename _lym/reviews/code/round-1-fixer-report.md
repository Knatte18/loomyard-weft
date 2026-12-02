---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1 (commit `600bf6d90`): deleted `TestBeginRefusesOnlyTheBuildsTheFarmRefusedForGood` from `internal/farmserve/update_test.go`.
  Its rows stay covered by the tests the review names; every import stays used.
- F2 (commit `3ec88b68c`): added two comment lines above `first.stopListener()` in `internal/farmserve/update_integration_linux_test.go`, saying the restarted farm may swap back before the first listener stops.
  The step order is unchanged.

`lym gate test ./internal/farmserve` ran tier0 with 0 failed.
No test was added or had an assertion changed, so no red-check applied.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
