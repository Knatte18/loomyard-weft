---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1 (`e4f449064`): `internal/shedengine/refusal_test.go`.
  `TestStatusWritesOutsideAStep_ClearTheRefusalKind` now seeds `HaltKind` and asserts it is empty after `Goto`, `Relaunch` and `WriteFailedStop`.
  New `TestStep_PersistsTheHaltKindUntilTheNextWrite` pins that a Halt Stuck persists blocked with its `HaltKind`, a Stuck without Halt persists none, and the next step leaves it empty.
  Red-checked: with the `kind = output.HaltKind` write in `run.go` replaced by `kind = ""`, and the `HaltKind` clears removed from `goto.go` and `failedstop.go`, a gate run of the two tests ran and failed (6 failures).
  The breaks were made together, not one at a time, so the report does not separate which assertion each break tripped.
  All breaks were restored, and `git diff` of those files was empty before the commits.
- F2 (`c9a36b85c`): `internal/reportengine/timingstops.go`, `settlerOf` credits the shed on a go-rule `SettleLandingRerun` record, and its doc comment names it.
  No test was added: the finding is no coverage gap.
- F3 (`b23d948e8`): `internal/shedrun/intents.go`, `FinishCancel` clears `HaltKind` beside setting the cancelled state.
  No test was added: the finding is no coverage gap.

The gate on `./internal/shedengine ./internal/reportengine ./internal/shedrun` passed after the changes (775 passed, 0 failed), and `lym loom lint-comments` was clean.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings; it left unchecked whether the `FinishCancel` change has a test of its own.

All four forks returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
