# shedverbs: stop loop-exited from naming a finished step as in flight

A `loop-exited` stop reported the step its step child started at as in flight,
even after the child had moved the status file on, for instance by skipping gated rows.
Someone applying the interrupted rule was pointed at a step that had already finished.

The stop's detail now reads according to how the status file moved:

- Not moved, or unreadable: the step the child started at is in flight, as before.
- Moved by the run's first write, or by a skip that left the run neither done nor paused:
  the status file's step is in flight.
  The detail adds where the child started, when that is recorded.
- Any other move: no step is named as in flight.
  The detail says the child finished a row and moved the status file.

Closes #522

## Design decisions

- The last history entry's outcome tells a skip from a verdict.
  Counting new history entries would not work, since a verdict can fold into the previous entry.
- The stop's error, way forward and interrupt policy still go by the status file's step, also after a verdict moved it.
  That is the row the run stopped at and the one a re-run steps.
- The `shuttle: session state disagrees` warning is left as it is.
  The session state is only logged beside the wait loop's classification, and the loop never acts on it.
  A `running` loop agrees only with a `busy` session, so an interrupted, idle weaver logs the warning.

## Known limit

A skip can route to a row whose entry gate then fails to evaluate, which fails the run with the skip as its last entry.
A loop killed before the child's exit is recorded still names that row as in flight.
A step that returns an error after a skip leaves the same status file and was in flight, so the two cannot be told apart.

## To check

- In `deadLoopStop` (`internal/shedverbs/loopwait.go`), check that a status file moved by a step's verdict
  is not reported as a step in flight.

## Merge danger

**Door:** two-way
**Blast radius:** shedverbs
