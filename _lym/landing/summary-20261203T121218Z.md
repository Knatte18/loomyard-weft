# The arbiter holds its review stop from before its agent starts

At an escalated Bouncer row, `lym loom circling accept` and `lym loom circling continue` admit one settler.
While the arbiter's in-flight marker stands before its deadline, only the run's arbiter may settle the stop.
Once the marker is gone, only another caller may.
In practice no caller ever saw the hold.
The arbiter's own verb was refused with "the caller is the run's arbiter, but no arbiter attempt holds the stop",
and the arbiter handed the stop on.
Meanwhile the run's parent could record a decision while the arbiter was still judging the same stop.

## Cause

`shedarbiter`'s fresh spawn wrote the marker only after `Shuttle.Start` returned.
`Start` returns once the session reads as started.
For the arbiter's session that read came only at its end.
In the driver traces of the refused runs, the arbiter session logs no `busy` state.
Its first session-state line is `idle-done`, just before the driver hands the run back.
So the marker was written once the arbiter had already finished, and the call's finish removed it at once.
The traces show the same order for `gate-tier-local-only` and `septim-ssh-shortcut`.
In `gate-tier-local-only`, the arbiter spawned at 21:20:08.
The run's parent ran `circling accept` at 21:20:14, and it passed.
The arbiter ran the same verb at 21:20:30, and it was refused.
The session went `idle-done` at 21:20:47.

## Change

- The call writes the marker, holding the attempt number and its deadline, before it starts the agent.
  It adds the strand once the start returns.
- A start that fails removes the marker, so a stop is not held until a deadline no agent works towards.
  A failed record after the strand was stopped removes it too.
  If the strand stop fails, the marker stays, since the arbiter may still be live.
- When a later call settles the same stop, a marker with no strand reads as no marker.
  Such a call falls back on the attempt record, as it did before for a start that never recorded its strand.

## Design decisions

- The fix leaves the shuttle's startup detection unchanged.
  The hold should not depend on when a session reads as started, so the marker goes down before the start.
  This change does not trace why the arbiter's session reads as started only at its end.
- The tackler writes its own marker after its start returns in the same way.
  No settling verb reads that marker, so this change leaves it alone.

## Tests

- `TestCall_SpawnPath` reads the marker from inside the fake shuttle's start.
  It expects the attempt and its deadline there, with no strand yet.
  On the code before this change the marker is absent at that point, so the test fails there.
- `TestCall_StartFailureReleasesTheHold` checks that a failed start names the failure and leaves no marker.

## Merge danger

**Door:** two-way
**Blast radius:** arbiter
