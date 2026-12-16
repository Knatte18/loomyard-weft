# Give the tenter start check room under load and say when it times out

A session's start inside tenter is preceded by a check start that probes every guarded path from inside the tent.
On a machine loaded by other test runs that probe ran up to about 30 s, and `runCheck` in `internal/tenting/tenting.go` killed it at its 30 s limit.
The error then read as an exec failure, `signal: killed`, with the way forward to make the lym binary runnable, though the binary ran fine.
Starts so failed at random under load, and the error pointed at the wrong fix.

## What changes

- `checkTimeout` rises from 30 s to 2 minutes, which leaves the probe room on a busy machine.
  The same limit bounds the wait for the probe's lock, as before.
- A check start killed at its deadline is now told apart from one that could not start.
  `runCheck` reads the context's deadline, since a killed start's exit error says only that a signal ended it.
  The error matches the new `tenting.ErrCheckTimedOut` and names the limit and the time the start ran.
- A probe lock another check held past the limit matches `tenting.ErrCheckTimedOut` too.
- `checkStart` in `internal/shuttleengine/tenter.go` answers a timed-out check with the way forward to start again once the machine is less busy, in place of the advice to make the binary runnable.

## Design decisions

- Of the two remedies the report allowed, more room or a retry as a transient failure, this takes more room.
  A larger limit fixes the failure where it arises and needs no retry policy across the callers.
  A retry would have repeated a probe of up to a minute on the machine already too busy to finish it.
- The limit is an unexported field of `Confinement`, zero taking `checkTimeout`, so a test can shorten it without a package variable.

## Tests

- `TestConfinement_CheckLineEndedByItsLimit` (`internal/tenting/probe_test.go`) runs a line that outlives a 200 ms limit.
  It asserts the error matches `ErrCheckTimedOut`, not `ErrRefused`, and names the limit.
- `TestRunner_StartsSessionsInTenter` gains a row: a timed-out check starts no session and names the limit and the less-busy way forward.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
