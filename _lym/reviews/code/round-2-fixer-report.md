---
dispositions:
  - id: F1
    disposition: deferred
    reason: "Second round deferred. The task's Goal asks that a process which only waits for another is no longer kept alive, and that a waiting verb loads only what it needs. Neither is built; only the lower collector growth target for waiting commands is. A `step --until-stop` run is a chain of processes: the waiter, a keeper that records how the loop ended even after the waiter is gone or the loop is killed, the loop, and the child step; `lym loom drive` runs the waiter in process. Folding any of these changes how a run is supervised and how a dead loop is reported, which a fix round cannot design, and no heap profile says what a waiting verb holds that it could skip loading. The parent decides: rule Goal point 2 outside this change, leaving the change description's `## Not covered` section as it stands, or send the run back to plan the folding."
---

## Changes

Nothing fixed.
No file in the repository changed, so no gate was run and no test was added or red-checked.

## Self-check

The change set was empty.

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

- F1: see its reason above.
  The review left unread which wait folds into which process; the loop's side of it is in `internal/shedverbs/loop.go`, `loopwait.go` and `loopkeeper.go`, and the driver's in `internal/loomcli/drivewiring.go` (`driverStep`).

## Handed to the parent

None.

## Rulings

None.
