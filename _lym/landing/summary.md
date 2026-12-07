# Hold the row-overrun chase off while the run is at work

The dobby's row-overrun stall opened when a running child had stood at one row past the row's bound, measured in awake time.
A run whose writer waited on a long test run, or whose agent was mid-turn, crossed that bound while working.
It was chased as an overrun, and under full autonomy a piecer was sent to nudge an agent that was busy.

## What changes

- The run notices already read, on each probe tick, whether a wait is live for the run and the session state of its agents.
  That read now also records whether the run is at work: a verify that is not paused, a registered gate runner
  or a cold fixer still within its timeout is live, or an agent is mid-turn.
- `readRunningStalls` opens no row-overrun stall while the run is at work.
  The time at the row still counts, so a run past its bound gets the stall on the first probe tick after the work ends,
  and its chase follows `beam.halt_chase_min` later.
- An already chased row-overrun stall of the current row is kept while the run is at work, so it is not chased twice.
  One not yet chased is dropped, so its chase interval starts over.
- A failed read of the child, its pause, its driver or its agent runs keeps the recorded row-overrun stall and opens none.
  So does a driver that reads dead.
  A failed read of the session states instead reads no agent as mid-turn.
- The chase's way forward, also in `contracts/orchrole/role-chases.md`,
  now says to nudge the agent holding the row rather than the one at work.

## Design decisions

- The at-work finding comes from the run notices' read on the same probe tick, so the stall chase reads nothing extra.
- `RunNoticeDeps.Agents` returns `workLive` beside `waitLive`.
  A parent-lock wait, a waiting row and an unheld shuttle wait marker are live waits but not work.
  The quiet notice still reads `waitLive`.
- `readAgentActivity` now reads the gate processes before those other waits, so their early returns cannot hide one.
- An agent mid-turn counts as work even with no gate process.
  A turn that ended with background tasks still running does not count, since a task that never ends would hold the stall off for good.
- Having the reply to a nudge read in Go, rather than by an agent reading the message journal, is left out.
  It is a separate feature, and the reported case no longer sends a piecer.

## To check by hand

- Whether `readAgentActivity` in `internal/battencli/wire.go` counts the right waits as work, a narrower set than `waitLive`.
- A run waiting only on a background task can be chased as an overrun,
  since `judgeAgents` in `internal/dobbyengine/runnotice.go` counts only a running turn.
- In `internal/dobbyengine/runstall_test.go`, failed child, pause and driver reads have no case of their own
  for keeping a recorded row-overrun stall.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
