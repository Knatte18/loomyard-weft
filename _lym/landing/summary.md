# Drop a stored five-hour reading once the plan stops reporting it

When an account's plan lost its five-hour window, its usage record kept the last five-hour reading for good.
`lym claude account show` went on listing it as stale, days past its reset, instead of `absent, the account's plan has no such window`.
The pick order and the fallback cap went on weighing that figure.
The cause is the usage merge in `internal/shuttleengine/claudeengine/accountstore.go`:
`mergeUsage` kept every window that only the stored record held.

`mergeUsage` now drops a stored window that the fresh reading lacks once the window's reset is at or before the reading's latest read time.
The record then holds the seven-day window alone, so the forecast marks the five-hour window as one the plan lacks,
the same as for an account whose plan never had it.
A stored window whose reset is still ahead is kept, as before.

## Design decisions

- **A window is dropped only after its reset has passed.**
  A reading can lack a window for more than one reason.
  The usage endpoint's answer holds a window as null when it has not started yet, and the status line drops a window it cannot read.
  A stored window that is still running still carries a real figure, so dropping it on one reading that lacks it would lose that figure.
  Once its reset has passed, the stored figure no longer counts whatever the cause, so dropping it is always safe.
  On a plan that has the window but has not started a new one yet, the window shows as absent until a reading carries it again.
  It binds nothing in that time, just as a reset window that counts as 0% used would.
- **The read time is the latest `ReadAt` across the reading's windows.**
  A reading with no `ReadAt` drops nothing.
  A reading with no windows at all is never merged, so it drops nothing either.

## Tests

`TestMergeUsage` in `accountstore_test.go` gets a regression row, `AStoredWindowTheReadingLacksIsDroppedOnceItsResetPassed`.
The existing row for a window only one side holds now gives the reading a read time before the stored reset,
so it pins that a stored window whose reset is still ahead is kept.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
