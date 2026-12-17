---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## What changed

- **F1** (`internal/runpusher/parent.go`): `unrecordedBlockers` reads `RunPastFinalize` again when `RunLanding` answers false, and skips a run now past its Finalize.
  `TestSettleParent_UnrecordedLandingCommit` has the new row `ARunFinishingBetweenTheReadsIsNotRefused`.
  The row's fake turns past once `RunLanding` is read, not on the second call of `RunPastFinalize` as the review proposed:
  `prepareParent` makes the first call, so a call-count fake would answer true at the first read in `unrecordedBlockers` and pass without the fix.
  Red-checked: with the second read's skip removed, the row failed with `errParentRefused` and one recorded refusal.
- **F2** (`internal/runpusher/seams_test.go`): new table test `TestParentSeams_RunLandingReadsTheStatusAndTheDriverLocks` over the live `RunLanding` read.
  The review left the pair kit unverified: the existing `pairTargetIn` helper builds a pair that `pairOf` accepts.
  Red-checked in `internal/runpusher/parentseams.go`, with every break restored:
  - without the running-state check, `BlockedUnderItsDriverLock` failed;
  - with only the driver lock probed, `RunningUnderItsRunLock` failed;
  - with only the run lock probed, `RunningUnderItsDriverLock` failed;
  - without the absent-directory return in `lockHeld`, `RunningWithNoScratchDirectory` failed.

  `RunningWithBothLocksFree` is the negative row and was not broken on its own.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: the header of `seams_test.go` did not cover the new test. Fixed.
- fix-proposal, LOW: the new comment in `unrecordedBlockers` claimed every finished run recorded its landing. Fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
