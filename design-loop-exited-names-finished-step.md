# loop-exited names an already finished step as in flight

`loop-exited-names-finished-step` · Task · bug, shed, shuttle · draft

Depends on: [`cold-restore-bytes-in-lym`](design-cold-restore-bytes-in-lym.md)

Imported from [issue #522](https://github.com/Knatte18/loomyard/issues/522).

## What happened

Several runs halted `failed` at Weave (`interrupted-stop`) after what was likely a machine restart.
The restart itself is not the defect.
The `loop-exited` report names a step that the run's history shows as already finished:

> step Drift-Await was in flight under trace 450136f8755635b3, and the status file now reads Weave; loop exit: not recorded, since no process marked the loop's exit, and the machine has booted since the loop started, so a stop of the machine likely ended it

The history of the same note records `Drift-Await / skipped` and `Drift-Expect / skipped` before the halt at Weave.
The other runs' notes show the same pattern.

One of them also carried this stderr line for the stopped weaver strand:

> level=WARN msg="shuttle: session state disagrees" [...] loop=running state=idle-stalled cause=interrupt stands=loop

## Why it is abnormal

The report says an earlier step was in flight when the loop had already moved past it, which misleads whoever applies the interrupted rule.

## What to do

Record the step in flight each time the loop advances, so `loop-exited` names the step that was running (or say that the named step is the one the loop call started at).
Check whether the `session state disagrees` warning is expected for a weaver interrupted this way.

Provenance: test-cut-board-creel-slack/loom-halt.md, test-cut-reed/loom-halt.md, test-cut-shuttle/loom-halt.md
