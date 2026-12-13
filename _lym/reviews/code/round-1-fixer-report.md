---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Made the proposed change, plus an onExit hook on QuitRecord that the proposal did not have: with the leftovers ended inside QuitRecord, a dump copied after it returned could be truncated by the next holder of the free lock, so the copy now runs before those ends."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Round 1 fixer report

## Changes

- **F1** `quitRecord` plans the record's units before the SIGQUIT and, once the process has exited, ends its group and descendants.
  It returns the process with the ended members, and a `*SurvivorsError` for survivors.
  `endHolder` returns that error, since no later `EndRecord` finds what the exited pusher left.
  Updated the `QuitRecord` doc, `runproc/doc.go`, `PATTERN-child-processes` and the change description.
  Added the group-member row in `TestQuitRecord_SignalsOnlyTheRecordedProcessAndEndsWhatItsExitLeaves`.
- **F2** `keepStalledStderr` keeps the file only when it holds `proc.QuitDumpHeader`, which `websterengine` now uses too.
  The modification-time test, `stderrClockSlack` and `quitAt` are gone.
  Added the `AHolderWhoseStderrGoesElsewhere` row to `TestLockOrTakeOver_EndsOnlyAStalledHolderProcess`.
- **F3** `lockOrTakeOver` warns with the stacks path on every way out without the lock.
  A deferred call does it, so the two earlier error returns are covered besides the final one.
- **F4** Added the guard rows (caller, ancestor, other start time, unlisted pid, outliving the grace) and a `quitProcess` seam on `world`.
- **F5** A failed SIGQUIT other than `ESRCH` returns an error before the wait.
- **F6**, **F7**, **F8** Text fixes as proposed.

### Red checks

- With the guards in `quitRecord` and the start-time check in `liveness` broken, and the leftovers not ended,
  every row of `TestQuitRecord_SignalsOnlyTheRecordedProcessAndEndsWhatItsExitLeaves` failed on its signals or its ended list.
- With the dump-header test disabled, `AHolderWhoseStderrGoesElsewhere` failed: the other pusher's line was kept.
- With `onExit` moved after the ends, `ALeaderThatExitsHasTheGroupItLeftEnded` failed on the order of the signals.

## Self-check

- fix-code-consistency, MEDIUM, the copy now came after the leftovers were ended: fixed with the `onExit` hook.
- fix-code-correctness, LOW, the same copy window: merged with the finding above, fixed.
- fix-proposal, LOW, the same copy window: merged with the finding above, fixed.
- fix-code-consistency, LOW, `process.go`'s file header omitted the dump header: fixed.
- fix-code-consistency, LOW, the pattern bullet's "one" read as `QuitRecord`: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
