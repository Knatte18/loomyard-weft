# Name the step in flight, not the child's first step, in a dead-loop stop

Closes #522

A dead loop's `loop-exited` stop named the step its pid record captured when the step child started.
A step child moves the status file itself when it skips gated rows, then runs the row it reaches.
So a child that started at `Drift-Await`, skipped `Drift-Await` and `Drift-Expect`, and died in `Weave` was reported as "step Drift-Await was in flight".
The run's history already records that step as skipped.
That misleads whoever applies the interrupted rule.

`deadLoopStop` in `internal/shedverbs/loopwait.go` now names the status file's step as the one in flight once the status file has moved to another producer since the child started.
It also names the step the child started at:

> step Weave was in flight under trace 450136f8755635b3, in a step child that started at Drift-Await and moved the status file to Weave

A status file that has not moved, or one that reads no producer, keeps the old wording.
The existing row for a status file the child moved, in `loopwait_test.go`, now expects the new wording.

## Design decisions

- The fix reads the status file when it reports the stop, rather than having the child rewrite the loop's pid record each time it moves the status file.
  Only the child knows when it moves the status file.
  The pid record belongs to the loop process, so a rewrite from the child would put a second writer on it.
  The status file already records the row the child reached.
  The stop's way forward and interrupt policy already read the status file's step.
- The `shuttle: session state disagrees` warning with `loop=running state=idle-stalled cause=interrupt` is expected for a weaver interrupted this way, so it stays as it is.
  The session's transcript shows the interrupt before the wait loop's own classification sees the session stop.
  The session state runs in shadow mode: `stands=loop` says the loop's classification decides, and no action follows the warning.
  Logging such pairs is the reason shadow mode exists.

## Merge danger

**Door:** two-way
**Blast radius:** shedverbs
