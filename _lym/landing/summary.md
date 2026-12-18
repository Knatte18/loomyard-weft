# Re-step a child left failed by a beam stop's resumable loop end

A beam stop ends each run loop its dobby drove and marks the loop as ended for the run's next driver.
When the next dobby's pass is the first to find the dead loop, the Go driver reads `resume_stop` from the loop's envelope and re-steps the run.
When a caller outside a Go driver finds the dead loop first, it writes the child's status `failed` with cause `loop-ended-by-lym-for-resume`.
Batten's halted arm then left that run halted, and only a hand-run resume moved it on.

Now the dobby's pass re-steps such a child itself.

## What changes

- `shedverbs.ResumeStopFailure` reports whether a status is the failed stop of a loop ended for the run's next driver.
  It reads the cause clause of the status's error, so it sits beside `interruptedError`, which writes that text.
- `battenshed.InnerRunDeps` gains a `ResumeStop` seam, which `battencli` wires to `shedverbs.ResumeStopFailure`.
  A nil seam switches the re-step off.
- The Run-Shed row's halted arm re-steps a failed child that `ResumeStop` marks, once per halt, through the child's bootstrap (`innerrun_resumestop.go`).
  It spawns only while no driver strand is live or retiring and neither the child's run lock nor its driver lock is held.
  A dead driver strand does not count as a driver at work: the bootstrap starts a fresh driver in its place.
  The re-step runs before the revive, and no spawn starts while another machine owns the run.
  A refused spawn is retried a notice probe later, at most five times.
  The halt's stop key, whether its spawn went, and the attempt count are kept in the row's memory record, so a batten restart repeats nothing.
- `battenshed.HaltQuiet` reads false while a resume re-step of the halt is owed and due.
  The dobby then gives the run a pass instead of holding it as a quiet halt.
- `reviveDeadDriver` moves from `innerrun.go` into `innerrun_haltquiet.go`, beside the revived marker it writes.
  This keeps `innerrun.go` under its file-length ratchet entry, which drops to the new count.
- The package docs of `battenshed` and `dobbyengine`, and the `ChildHaltQuiet` field doc, name the new re-step.

## Design decisions

- Batten's Run-Shed row reads the child's status on every pass, so it is where the re-step goes.
  The run's own Go driver cannot do it: a failed child has no driver left to step it.
- The re-step is bounded to one spawn per halt, keyed by state, row and history length, as the binary re-step is.
  If the dead loop's envelope could not be written, the failed status still carries the resume cause.
  That case gets one re-step and no more, since the next stop at the same halt finds the spawn already made.
- A live or retiring driver strand is left to work, and the re-step waits for its next due check.
  The run's Go driver keeps its own `resume_stop` rule for a dead loop it finds first.

## To check by hand

- Stop a beam while a run's loop is in flight, report the dead loop with a caller outside the Go driver (such as an llm driver's step), then start the beam.
  Confirm the next dobby re-steps the run from the row it stood on.
- Repeat with an llm-driven child whose driver strand reads dead.
  Confirm the bootstrap starts a fresh driver and no revive runs first.
- A cancel and a hand-over to another machine still leave the run halted: their cause is `loop-ended-by-lym`, which `ResumeStopFailure` does not match.

## Merge danger

**Door:** two-way
**Blast radius:** battenshed
