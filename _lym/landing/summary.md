# Re-step a failed child whose loop a beam stop ended for resumption

`lym beam stop` ends a run's loop so that the next driver resumes it.
If a caller outside a Go driver reported that dead loop before any dobby's pass found it,
the run was written failed with cause `loop-ended-by-lym-for-resume`, and no driver was left to re-step it.
The next dobby's pass skipped the run, so it stayed halted until someone resumed it.

Batten's Run-Shed row now re-steps such a failed child through its bootstrap, once per stop, when a pass reaches it.
A dobby also gives the run that pass: a halted child with a resume re-step due no longer counts as quiet.
A failed status written again at the same halt counts as a new stop.

## Design decisions

- The stop is recognised by the clause `interrupted (loop-ended-by-lym-for-resume)` in the failed status's error,
  the one mark of the cause that the status file keeps.
  `shedverbs.ResumeStopFailure` reads it, next to the code that writes it, and `loom-status-spec.md` now states it.
- The re-step waits while the child's run lock or driver lock is held, and does nothing while another machine owns the run.
- It runs ahead of the revive of a dead driver strand, because the bootstrap itself starts a driver or resumes a parked one.
- A refused or failed spawn is retried with a doubling wait and is given up after a capped number of attempts.
  A refusal because the driver has not parked yet or is busy does not count toward the cap.
- `reviveDeadDriver` moved unchanged from `innerrun.go` to `innerrun_haltquiet.go`,
  and the file-length ratchet for `innerrun.go` drops to match.

## To check by hand

- The new tests drive the row with a fake spawn and status.
  A real `lym beam stop`, followed by an outside caller reporting the dead loop and then a dobby's pass, was not run.

## Merge danger

**Door:** two-way
**Blast radius:** batten
