---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- **F2** (`faba413ea`): `usageLimitRecording` gained `limitedStop`, the recorded Stop naming the whole transcript.
  `FailedHoldCountsAsNotHeld` removes `run.json`, appends that line, leaves both clocks and expects asking.
  The summary's design-decisions bullet says so.
  Red check of the fact the review left unverified: with `holdAtUsageLimit` returning true on a failed hold,
  `TestAwait/FailedHoldCountsAsNotHeld` failed with status running where asking was wanted.
- **F3** (`faba413ea`): deleted the `UsageLimitedTurnEndTheRunnerHoldsIsRunning` row.
  `await_test.go` held no other row that pinned a held fixer within a short wait.
- **F4** (`32ab72dbc`): `source.transcript` in the corpus case now names the project directory by placeholder.
- **Self-check follow-up** (`eef134dde`):
  - Added `HeldStopTurnEndIsNotAsking` (run record present, `limitedStop`, running).
    With the `if !held` guard in `await.go` made always true, it failed with dead/asking.
  - Added `UnheldAPIErrorTurnEndIsNotAsking` (run record removed, the StopFailure, running).
    With `TurnEndedAfter` made to count `SessionSignalAPIErrorTurnEnd`, it failed with dead/asking.
  - Rewrote the `FailedHoldCountsAsNotHeld` comment and the summary bullet to give the cause the code has.
  - Updated the `loadUsageLimitRecording` doc to name the `turnEnd` line, and moved the run-record removal into `removeRunRecord`.
  - Recorded the `Loosened-Check:` trailers for the removed row and the replaced timeout expectation.

Both breaks of each red check were restored, and `git status` was clean afterwards.
The gate passed on `internal/gatefixer` after the last test change,
and on `internal/shuttleengine/claudeengine` after the F4 edit.

## Self-check

- fix-code-correctness, MEDIUM, false cause in the `FailedHoldCountsAsNotHeld` comment and summary bullet: fixed as proposed.
- fix-consistency, LOW, no `Loosened-Check:` trailer for the removed row: fixed as proposed, in `eef134dde`.
- fix-consistency, LOW, `loadUsageLimitRecording` doc says "the Stop": fixed as proposed.
- fix-proposal, MEDIUM, no row fails when a held fixer's counted turn end is read as asking: fixed as proposed.
- fix-proposal, MEDIUM, false cause in the F2 text: fixed as proposed (duplicate of the fix-code-correctness finding).
- fix-affected-set, MEDIUM, missing `Loosened-Check:` trailers: fixed as proposed (merged with the fix-consistency trailer finding).
- fix-affected-set, LOW, no row pins an unheld StopFailure as not asking: fixed as proposed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
