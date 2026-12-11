---
dispositions:
  - id: F1
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Fixer-report, round 1

F2 and F3 are `decision`-class and sit with the parent, so this report leaves them out.

## Changes

- F1 (commit `15cc60ae6`, comment shortened in `20e1d25de`):
  - `skipsCheck` in `internal/loomcli/prepush.go` now takes a `currentProducer` seam returning `(string, shedengine.State, error)`.
  - `prePushCheckOf` returns `status.CurrentProducer, status.State, err`.
  - The check is skipped only when `producer == loomshed.NameFinalize && runState != shedengine.StateDone`.
  - The doc comment now says the skip holds while Finalize runs.
  - `TestSkipsCheck` in `internal/loomcli/prepush_test.go` feeds the state through the seam.
    `AtFinalize` carries state running, and the new row `DoneAtFinalize` expects the check to run with a producer read.
  - `skipsCheck` has one caller, `prePushCheckOf`; the grep showed no other.
  - Red-check: with the state condition removed the build failed, which proves nothing.
    Replacing it with `|| runState == "never"` made `TestSkipsCheck/DoneAtFinalize` fail through `lym gate test ./internal/loomcli -- -run TestSkipsCheck`.
    The break was restored and `lym loom lint-comments` reported ok.
- F4 (commit `d89704344`): the failure message in `internal/reportengine/timing_test.go` names the row through `legacyFrictionReflectRow`.
- The `loomcli` and `reportengine` packages pass under `lym gate test`.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings. One non-finding note: `internal/loomcli/doc.go:313` says the reconcile is skipped "at Finalize", which is mildly imprecise now; left as is.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
