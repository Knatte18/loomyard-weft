# A run whose account switch answers no waits out its usage limit

A run whose engine's account switch answers false at a usage limit now waits the limit out instead of re-sending the turn as an API error.
That is the case for a worktree on a fixed account, where the data may be bound to one account.
Before, such a run re-sent the turn after a 30-second backoff and ended as `OutcomeAPIError` once its retries ran out.

## What changes

- `internal/shuttleengine`: at both sites that take a false switch, `switchAccountAtLimit` and `switchAtLoadLimit`, the run holds the limited turn end.
  It neither counts nor re-sends the turn until the limit's stated reset, or `UsageLimitFallback` (30 minutes) after the reading when the limit states none.
  The wait never runs past seven days after the limit was read, since a stated reset is parsed with no cap and a dated clause may resolve into the next year.
  The turn is then re-sent once; another limit starts another wait.
  A stop or the pane's death ends the wait, and so does a turn start the session took up on its own.
  A pause leaves the wait running but defers the re-send until it lifts.
- The run's own deadline counts no time of the wait.
- The skill-load turn waits the same way, and the load turn is sent again after the reset.
- `UsageLimitFallback` moved from `claudeengine` into `shuttleengine`, so the wait and the switch share it.
- Each wait is kept in the run record as `UsageLimitWaits`, an optional field, beside the pause record's paused time.
  `RunState.UsageLimitWaitWithin` and `Runner.UsageLimitWaitWithin` read it as a duration inside a window.
  A wait restores from the record when a `Wait` re-attaches, and an unended one goes on.
- `Runner.HoldAtUsageLimit(guid, turnEnd)` serves a run that no shuttle `Wait` awaits.
  It asks the account switch once per turn end, records the capped wait when the switch answers false, and re-sends the turn once after the reset.
  A switch that answers true keeps today's behaviour.
- Every caller that bounds a run by a deadline of its own extends that deadline by the recorded wait before each deadline check:
  - `sheddriver`'s tackler, through `extendDeadline` beside the paused time, the marker check on re-entry included;
  - `shedarbiter`'s call;
  - `dobbyengine`'s describe and tidy strands;
  - `gatefixer.Await`, which also calls `HoldAtUsageLimit` on a usage-limited newest turn end before it classifies the fixer dead.
- `beamcli` and `websterengine` wire the new reads in.
- The orch watcher keeps its own usage-limit wait.
- `testkit/shuttlefake` gains a usage-limit turn end for the tests.
- `PATTERN-daemon-wakeups` notes the load turn's new wake-up while it waits out a limit.

## Design decisions

- The wait lives in `shuttleengine`'s run loop behind the engine's switch answer, so Claude specifics stay in `claudeengine`.
- The record field is optional and keeps the record's tolerance for unknown keys, so an older reader ignores it.
- A wait whose record write fails is logged and the run still waits.
  The run's own deadline keeps counting the wait from memory, and a caller reading the record misses it.

## To check by hand

- A failed record write can leave the in-memory wait and the one on disk apart.
  The run's deadline still counts the wait, but a caller that reads the record extends its own deadline by less, or not at all.
  See `beginUsageLimitWait` and `finishUsageLimitWait` in `internal/shuttleengine/usagelimitwait.go`.
- No run against a live usage limit was made; the tests drive a fake clock and `testkit/shuttlefake`.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
