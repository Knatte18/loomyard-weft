# Leave a session's own gate-call waits out of its run deadline

A session whose work is long `gate test` runs spent its time limit blocked in its own capped gate calls.
An agent can only poll such a call in the foreground, so a session with several runs of about 25 minutes was stopped as timed out while it did what it was told,
and its row halted with a way forward that started the row over in a fresh session.

The shuttle run deadline already moves out by detected machine sleeps, pause coverage and usage-limit waits.
It now also moves out by the spans in which the run's own strand had a detached gate call going.

## What changes

- `internal/gatecli`: a detached run's `request.json` now records `strand`, the full name of the strand whose call started the run.
  `CallWaitsIn(anchorPath)` returns a reader of one strand's call spans in the worktree's detach directory.
  A call runs from its request's write to its exit's write; a call with no exit yet runs until the earlier of now and its lease's deadline,
  so a call its caller stopped polling stops counting once the lease lapses.
  A run that ended before the window is skipped on a stat of its exit file, before its request is read.
- `internal/shuttleengine`: `Runner.SetGateWaits` takes such a reader.
  `observePause` adds the spans it reports for the run's strand, from the run's creation to now, to the union of excluded intervals that moves `deadline`.
  A runner never told one excludes nothing, as before.
- `internal/loomcli` and `internal/webstercli`: the hub runners of loom and Webster are wired with the reader for their worktree.
- Package docs of `gatecli` and `shuttleengine` state the new exclusion.

## Design decisions

- The exclusion keys on lym's own record of a running call, the detach run directory, rather than on a provider transcript's pending tool call.
  It is engine-neutral, and the lease bounds a call whose caller went away.
- Spans are matched by the strand that started the run.
  Bound: a call that joins a run another strand started adds no span; that run counts for its starting strand alone.
  A request an older front wrote carries no strand and matches none.
- `internal/shuttleengine/run.go`, `wait.go` and `internal/loomcli/wiring.go` are on the file-length ratchet, so they keep their line counts:
  the setter and reader live in a new `shuttleengine/gatewaits.go`, the loom wiring in a new `loomcli/gatewaits.go`,
  and the `Runner` type comment, which wrapped at a fixed column, is one line now.
- Only the loom and hub Webster runners are wired, since their sessions are the ones that make long gate calls in a task worktree.
  Other runners, such as the standalone Webster runner, keep counting the wait.

## Tests

- `TestRun_Wait_DeadlineExcludesSleptAndPausedTime` gains a row in which a three-hour gate call of the run's own strand is excluded, so a one-hour run times out one counted hour later.
  The row does not build on the parent, which has no `SetGateWaits`.
- `TestCallWaitsIn` covers the reader: an ended call, a running call cut at the window, a lapsed lease, a run with neither lease nor exit,
  another strand's call, calls outside the window, an empty strand and the start order of the result.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
