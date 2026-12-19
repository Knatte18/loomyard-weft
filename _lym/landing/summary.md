# Drop a stale usage window once a later reading lacks it

An account whose plan lost its five-hour window kept the last reading of it for good.
`lym claude account show` listed it as a stale figure, the forecast weighed it, and the window never read as absent.
The cause is that `mergeUsage` kept every window that only the stored record held.

Now a stored window that a reading lacks is dropped once its reset is at or before the reading's latest `ReadAt`.
The account then shows the window as absent, and no five-hour forecast refuses or bounds its sessions.
The rule covers every window name, not only `five_hour`.

## Design decisions

- **The drop waits for the stored reset.**
  A missing window has more than one cause: the plan dropped it, or the next window has not started.
  A lacked window whose reset is still ahead therefore stays, and its figure is weighed until that reset.
  From then on the forecast counts it as 0% used, and the next merged reading taken after the reset drops it.
  A five-hour figure kept this way is at most five hours old.
- **A dropped window does not behave like a reset one.**
  While no rate is measured, the fallback cap holds the account as one with no five-hour reading,
  where a window that had reset and read 0% used left room.
- The doc comments on `Absent` and `lacking`, and `docs/reference/claude-accounts.md`, now describe the record as it
  stands rather than what the account ever reported.

## Tests

`TestMergeUsage` covers a lacked window kept while its reset is ahead, dropped after it,
and dropped when the reset equals the read time.

In the integration tests, `writeExecutable` now writes under `syscall.ForkLock`,
and the stubs written after a test has gone parallel go through it.
A child forked by another test could otherwise hold a stub open and fail its start with "text file busy".

## To check by hand

- In `mergeUsage` (`internal/shuttleengine/claudeengine/accountstore.go`), the drop waits for the lacked window's reset
  instead of happening on the first reading that lacks it.
  Check that weighing the kept figure until then is acceptable.
- In `fallbackCapHolds` and the forecast (`internal/shuttleengine/claudeengine`), check the behaviour of an account
  whose window was dropped only because its next window has not started:
  it reads as absent, which is not the same as a reset window at 0% used.
- `lym claude account show` was not run against an account holding a stale reading.
  The record changes only when a new reading is merged into it.

## Merge danger

**Door:** one-way
**Blast radius:** claudeengine

A revert does not restore a window already removed from a usage record.
What is lost is a cached reading past its reset, and a later reading stores the window again if it still exists.
