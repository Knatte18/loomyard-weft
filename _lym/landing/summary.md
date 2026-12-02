# Keep an ended usage-limit wait until a record write carries it

A run that ends a usage-limit wait while the relaunch-record write fails keeps the ended wait in memory.
Before this change, the held wait reached the record only through the two writers that folded it themselves, `beginUsageLimitWait` and `finishUsageLimitWait`.
When the writes that began and ended a wait both failed, the next successful `updateRelaunchRecord` from any other caller dropped the ended wait, so the run's deadline stopped excluding that interval after a reload.

## What changes

- `updateRelaunchRecord` now folds the held ended waits into every record it writes, and empties the held list once a write succeeds.
  The fold no longer depends on which caller makes the write.
- `Stop` folds the held waits into the record it writes and into the handle's copy, and empties the held list once its write succeeds.
- When the record is already terminal, `updateRelaunchRecord` leaves it as it is.
  The handle's copy still takes the held waits, and the run keeps holding them.
- `beginUsageLimitWait` and `finishUsageLimitWait` no longer fold or clear the held list themselves, and `clearUnrecordedUsageWaits` is removed.

## Design decisions

- The fold and the clear moved into `updateRelaunchRecord` so a successful write is the only event that empties the held list.
  A failed write returns the handle's copy to what it was and leaves the held list untouched.
- A write that finds the record terminal does not clear the held list, since the record never took the waits.

## Tests

`TestRun_UpdateRelaunchRecord_CarriesAnEndedWaitTwoFailedWritesLeftOut` makes the record writes that begin and end a wait fail, then makes a third write fail on a read-only run directory.
After the directory is writable again, a fourth write from another caller must leave the record holding the one ended wait, with its start, end, offset and `Ended` flag.
The test skips when the run directory stays writable under the user, as when running as root.

## To check by hand

- The new test never asserts the held list's contents between writes.
- No test pins `Stop` carrying a held wait into the record or clearing the held list after its write succeeds.
- No test pins the terminal-record path: `updateRelaunchRecord` on a record a stop made terminal folds the held waits into the handle's copy and keeps the held list.

## Merge danger

**Door:** two-way
**Blast radius:** shuttleengine
