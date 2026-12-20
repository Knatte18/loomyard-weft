---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1: in `internal/runpusher/newdeps_conditions_integration_test.go`, the `AnAuthRefusalStopsAPair` step now runs right after `NothingStandingHolds`, before `HandOverMarkOfTheRunStops` (commit `2750c198a`).
  - Red check: with `fabricengine.ClearPushFailure` changed to remove nothing, `TestNewDeps_ConditionsStopOnAHandOverMarkOrARefusedPush` ran at tier1 and failed at `HandOverMarkOfTheRunStops`, which got the refusal reason in place of the hand-over reason.
    The break is restored.
- F2: the `Top-level tests` row of `_lym/landing/summary.md` reads 24 and 24, matching the count of `func Test…` declarations other than `TestMain` in the package.
  `lym loom validate-description` passes.
  The file is a run record, so nothing was committed for it.
- Self-check finding: gofmt spacing on the step table (commit `97c7906cb`).

The final tree passed `lym gate test --guards ./internal/runpusher` and `lym gate test --tier 1 ./internal/runpusher`.
The latter had no verdict on the farm, which ran short of free space, and passed on this machine.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: the F1 edit dropped a space in the step table, leaving the file not gofmt-clean. Fixed.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
