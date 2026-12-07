# Hold the row-overrun chase off while the run is at work

The dobby's row-overrun stall opened when a running child had stood at one row past the row's bound, measured in awake time alone.
A run whose writer waited on a long gate run, or whose agent was mid-turn, crossed that bound while working.
It was chased as an overrun, and under full autonomy a piecer was sent to nudge an agent that was busy.

## What changes

- The run notices already read, on each probe tick, whether a wait is live for the run and the session state of each of its agents.
  A live wait is a registered gate runner, a cold fixer, a verify, a parent-lock wait or a waiting row.
  That read now also records whether the run is at work: a wait is live, or any agent's session reads busy.
- `readRunningStalls` opens the row-overrun stall only when the run is not at work on that tick.
  The time at the row still counts while the work lasts, so the stall opens on the first probe tick after the work ends,
  and its chase follows `beam.halt_chase_min` later as before.
- When the agents' read fails on a tick, the recorded row-overrun stall is kept and no new one opens, as a failed read keeps the idle stall.
- The package doc, the stall-kind comment and the `AgentRun` session-state comment say the same.
  The quiet notice is unchanged: a busy session state still decides no run notice.

## Design decisions

- The at-work finding reuses the run notices' existing read on the same probe tick, so the stall chase makes no extra read of the run's agents or processes.
- An agent mid-turn counts as work even with no gate process, since a long tool call shows as a busy session with no other signal.
- Having lym read a nudge's reply itself, rather than an agent reading the message journal, is left out of this change.
  It is a separate feature with its own design.
  With this change the reported case no longer sends a piecer at all.

## Tests

`TestKnockOffs_RowOverrunStall/WorkUnderWayHoldsItOffUntilTheWorkEnds` in `internal/dobbyengine/runstall_test.go` covers three cases: a live gate process, an agent mid-turn and an unreadable agents read.
In each, a row standing three hours past a 90-minute bound gets no chase while the work lasts.
Once the work ends, it gets one chase `beam.halt_chase_min` later.

## Merge danger

**Door:** two-way
**Blast radius:** dobbyengine
