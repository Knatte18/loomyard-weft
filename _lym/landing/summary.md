# Name a step loop's signal sender and halt lym's ends as deliberate

A step loop that received a terminating signal recorded the signal and never its sender,
so a loop that `lym` ended on purpose halted as `interrupted-stop`, like one killed from outside.

Closes #477

## What changes

- A loop's signal mark now names the `lym` process that ended it (pid, command line and time),
  or says the sender was outside `lym`'s ends of the run's processes.
- A loop that catches a signal from one of those ends stops with the cause `loop-ended-by-lym`,
  and its envelope carries `loop.deliberate_stop`.
  So does the stop of a pair's session end, read from the teardown's mark.
- Loom's halt note classes the caught-signal stop as the new `deliberate-stop` kind, and the run report gives it no failure class.
  A session end's stop writes no halt note.
- A cancel or a teardown kills the loop outright before its end sequence, so that loop catches no signal.
  If the cancel or teardown then fails and restores the loop's pid file, the stop is still `loop-exited`,
  and its halt `interrupted-stop`.
- Both drivers, the Go one and the LLM one, hand a deliberate stop back with no re-step and no re-launch.
- A signal from outside `lym` stays `interrupted-stop`.

This does not establish who sent the SIGTERM in the issue's report.

## Design decisions

- The run is still written `failed`.
  Leaving the status unwritten would risk a restarted loop re-stepping a run that `lym` meant to end.
- The sender travels in an end notice, a `<pid>-<start time>.end` file that `internal/runproc` writes before its first signal.
  In the end sequence over registered processes (`End`, `EndSparing`, `EndRole`, `EndRecord`, `EndSubject`),
  every process about to be signalled gets one, descendants included, and so does each record the end covers.
  `EndProcess` and `QuitRecord` write none.
- A notice that cannot be written is logged and never stops the end.
  The loop then reports an outside sender.

## To check

- Ending only a part of a run also marks the loops below it as deliberately ended.
  Ending a dobby, as `stopBeamDobby` in `internal/loomcli/pawlwiring.go` and the orch bring-down do,
  signals the batten loops running below it.
  Each then stops as `loop-ended-by-lym` and waits for a resume, where its driver could re-step it before.
  A restarted dobby does not lift that.
  This is read from the code and was not driven.
  Decide whether a loop signalled only as a descendant should count as ended on purpose.
- A live Go driver must not re-step a deliberate stop under the reinvoke policy:
  the case in `decideDrive`, `internal/sheddriver/driverules.go`.
- A real end sequence must lead to a deliberate halt:
  `TestLoopIntegration_ChildTreeDiesWithLoop` in `internal/shedverbs/loop_unix_integration_test.go`.
- A teardown's stop must be classed as deliberate: the teardown branch of `deadLoopStop` in `internal/shedverbs/loopwait.go`.

## Merge danger

**Door:** two-way
**Blast radius:** runs
