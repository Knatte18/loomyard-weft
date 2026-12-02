---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- F1 (commit 0f43b1908): `SevereState.Stalls` comment in `internal/dobbyengine/severe.go` now reads "those of its stop and its driver".
- F2 (commit 297cd0a5d): row renamed to `AnIdleStallAfterAnEndedArbiterStallIsChasedAndNeverPosted` in `internal/dobbyengine/severe_test.go`; act and want values unchanged, so no red-check applies.
- F3 (commit cd55238cb): `contracts/orchrole/role-autonomy.md` now says "any other stall there not yet chased gets no chase of its own".
- F4: `_lym/landing/summary.md` Merge danger line now says an older binary drops the fields on its next write of the run's memory.
  Not committed, since the file lies under `_lym`; `lym loom validate-description` answers ok.

Gate: `lym gate test ./internal/dobbyengine` tier0 passed, 1034 tests, none failing.

## Self-check

All four forks returned reports: fix-code-correctness, fix-consistency, fix-proposal and fix-affected-set each reported no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
