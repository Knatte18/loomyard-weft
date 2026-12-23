---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "Only an applied attempt that was handed to the parent counts as absent. The proposed skip of every handed-back attempt also dropped the current stop's hand-on time, since the hand-back record is written before the park marker, and the hold already compares a hand-on time with the stop's own start."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "No sentence names the file-length test as not run: it was run with this round's change (cmd/lym was a gate target) and passed, so the sentence would be false."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

## Changes

- F1: `resumeOpenAttempt` judges each attempt by its own record's spawn time, `AttemptEnvelope` returns that time, and `attemptClosed` is gone.
  New row in `TestGoDriver_Settle` for an arbiter attempt spawned after a hand-back with no spawn record.
  Red-checked: with the spawn time shifted back, the row failed with a step the row does not script.
- F2: `lym loom commit-records --park` records a hand-back for a halted run, through `recordParkHandBack`.
  The command's help, `doc.go` and the change description name it, and the description's bullet on a driver that writes no settle records is gone.
  The fact the fix marked unverified holds: `settledStopAt` skips a record with no `StopID` (`internal/sheddriver/stopidentity.go:209`).
  `TestCommitRecordsVerb` runs the command over a blocked and a running status.
  Red-checked: with the call removed from the command, the blocked case failed.
- F3: `driveHandBack.Cause` carries the failure, and `reportFor` uses it when the stop has no reason and no error.
  No test added, so nothing to red-check.
- F4 (fixed differently): `newestOpenAttempt` in `holdreading.go`, with two rows in `TestHoldReading`.
  Red-checked: the applied row failed with the skip disabled, and the hand-on row failed with every handed-back attempt skipped.
- F5: new row in `TestDriveHandBack`.
  Red-checked: with the reason dropped from the run-stopped notice, the row failed.
- F6: the renamed subtest of `TestBeamFlow_ParentsVerbsAndNoticesFollowTheBeam` asserts batten's `Closed` seam.
  Red-checked: with a wrong records path, the subtest failed.
  The sentence saying the wiring has no test is gone from the change description.
- F8: the blast radius line reads `sheddriver`.
- F9: `sheddriver/doc.go` and the header of `settle.go`.
- F10: the comment on `TestCall_Rerun` is deleted.
- The file-length ratchet entry of `drive.go` is lowered from 1030 to 1027.

## Self-check

- fix-code-correctness, MEDIUM (the F2 test passed without the command's call): fixed; the test runs the command.
- fix-code-correctness, LOW (the hold lost a handed-back attempt's hand-on time): fixed with my own change to F4, above.
- fix-code-correctness, LOW (an unreadable attempt record stepped with no log line): fixed; `resumeOpenAttempt` warns for each unreadable attempt. No test, since only a log line changed.
- fix-proposal, LOW (the same unreadable attempt record): merged with the finding above, fixed.
- fix-code-consistency, LOW (`shedrun` comments called the settle records the Go driver's): fixed.
- fix-code-consistency, LOW (the file header, the `--park` flag help and `loomcli/doc.go` left out the record): fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
