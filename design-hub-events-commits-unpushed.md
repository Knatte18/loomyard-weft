# Hub-event commits on the board branch get no pusher, so the dobby's 'not yet on origin' notice repeats every 30 minutes

`hub-events-commits-unpushed` · Task · bug, enhancement, dobby, board, pawl · draft

Two dobby wording and wiring fixes, both in `internal/dobbyengine`, the second also in `internal/pawlengine`.

## Board owed line names its way forward

Imported from [issue #430](https://github.com/Knatte18/loomyard/issues/430).

Seen on hub pyt (Knatte18/lym-python), prime idle, no runs:
the dobby posted "not yet on origin: the board, owed since <time> (30m), no pusher has tried it yet" every 30 minutes.
Each time `_bolt` main was ahead of origin/main only by `hub events: append` commits.
`lym fabric push` pushed nothing for it, and `lym board sync` pushed it.

Since then a hub-event append starts the board pusher (`internal/boardengine/events.go`, `StartPusher`),
and 0db4cff39 (`board-pusher-never-pushes`) fixed the pusher's loop, bounded its lock waits,
and made every push of the board's checkout, `lym board sync` included, settle the board's owed entry.

Left: the dobby's owed line for an entry no pusher has tried (`owedLine` in `internal/dobbyengine/pushsummary.go`) names no step.
For the board it names `lym board sync` as its way forward.
Before building, check on the live hub that hub-event commits now reach origin within the pusher's interval;
if they do not, report it rather than widening this task.

## Root-driven beam: describer and Beam-Await notices

A root-driven beam runs no dobby of its own, so no describer agent rewrites its change description after a member lands:
only a self-driven beam's dobby wires the describer.
The dobby that drives a root-driven beam already asks its landing; it runs the describer for it the same way.

Beam-Await's dobby-down notice for a root-driven beam (`internal/pawlengine/beamawait.go`) reads the driving dobby's liveness
but still names `lym beam start <beam>`, which refuses a root-driven beam.
It names the start of the worktree that drives it instead, in every Beam-Await notice that names `lym beam start`.
