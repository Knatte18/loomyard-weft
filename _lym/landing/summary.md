# Carry an ended usage-limit wait on every relaunch record write

A run that waits out a usage limit keeps each wait in its record, so a caller that bounds the run by its own deadline can extend that deadline by the wait.
When the record writes that begin and end a wait both failed, the run held the ended wait in memory in `unrecordedUsageWaits`.
Only the next wait write folded it back in.
Any other successful write through `updateRelaunchRecord`, such as the relaunch mark, reloaded the record without the wait and wrote it that way.
The record never took the wait.

## Changes

- `updateRelaunchRecord` (`internal/shuttleengine/stop.go`) now folds every held ended wait into each write.
  It empties `unrecordedUsageWaits` once a write succeeds on a record a stop has not made terminal.
- `beginUsageLimitWait` and `finishUsageLimitWait` no longer fold or clear the held waits themselves, and `clearUnrecordedUsageWaits` is gone.
- A new test, `TestRun_UpdateRelaunchRecord_CarriesAnEndedWaitTwoFailedWritesLeftOut`, makes the begin and end writes fail on a read-only run directory.
  The third write, a relaunch mark, then succeeds and must carry the ended wait.
  It fails on the previous code, where the record holds no wait.

## Design decisions

- The fold sits in the one shared writer rather than at each caller, so every relaunch-path write carries the held waits.
  Whole-state saves need no fold: the handle's copy already holds the ended wait whenever the held list is non-empty,
  since a failed write restores that copy and a successful one carries the wait.

## Merge danger

**Door:** two-way
**Blast radius:** shuttleengine
