# Make an unwritable failed stop a hard stop in the shed loop's envelope

When a `step --until-stop` loop stops on an error or an interrupted child, it records the run as failed in the status file through `shedengine.WriteFailedStop`.
A waiter that finds a loop gone records its `loop-exited` stop the same way.
When that write failed, for example because the status file could not be read or decoded, both paths logged a warning and printed the ordinary envelope.
The status file could keep reading `running` with no loop behind it.
After delivery the pid file was retired, so the next waiter saw a free lock, no pid file and no envelope, and started a fresh loop on a run whose last step had failed.

Both paths now report such a stop as a hard one, which a driver hands back instead of re-launching.
Only the report changes.
The status file is still left as found and the pid file is still retired, so a later `lym shed step <run> --until-stop` after delivery still starts a fresh loop on the run.
Nothing blocks it: the way forward in the error text asks for a report to the run's parent first.

## What changes

- A new `unrecordedStopError` in `internal/shedverbs/loop.go` renders the error of a stop the status file does not record.
  It names the write's error and the status file, then the error the status file would have recorded.
  It ends with a way forward that names the loop log and sends the stop to the run's parent before any re-run of `lym shed step <run> --until-stop`.
- `runLoop` uses that text as the envelope's error when the write fails, and clears the envelope's `kind` and transient class.
  The step record already on disk keeps its `kind`.
- `loopExitStop` in `internal/shedverbs/loopwait.go` does the same for a `loop-exited` stop.
  The text also opens `loop.detail` and fills the in-flight step's interrupted record when it has to write one.
- The shed driver stencil `contracts/stencils/shed/shed-template-driver.md` says `kind` may be empty, and lists an unrecorded stop among the stops to escalate.
- The package doc in `internal/shedverbs/doc.go` describes the hard stop.

New cases in `TestLoop_FailureStopLeavesStatusFailedUnlessBusy` and `TestUntilStop_DeadLoopStopsLoopExited` corrupt the status file and check the error, the empty `kind` and that the file is left as found.

## Design decisions

- `loop.stop` stays `error` or `interrupted`, and no new `kind` value is added.
  The empty `kind` is what makes the stop hard: the rule table in `internal/sheddriver/driverules.go` already hands back an error with no kind, and the stencil tells the prompt driver to escalate it.
  The error text tells a reader why; no driver decides by it.

## To check by hand

- The trailing way forward of an unrecorded stop still names a re-run: `unrecordedStopError` in `internal/shedverbs/loop.go` ends with "before any re-run of lym shed step <run> --until-stop".
  On the `loop-exited` path the same error also embeds the interrupted stop's own way forward, which says to re-run that command.
  Check that neither reads as permission to re-run before the parent has the report.
- The stencil's line "Never re-seed, and no `lym` verb fixes either." now follows a list of three cases, so "either" no longer fits it.

## Merge danger

**Door:** two-way
**Blast radius:** shed
