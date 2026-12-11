# Make an unwritable failed stop a hard stop in the shed loop's envelope

When a `step --until-stop` loop stops on an error or an interrupted child, it records the run as failed in the status file through `shedengine.WriteFailedStop`.
A waiter that finds a dead loop records its `loop-exited` stop the same way.
When that write failed, for example because the status file could not be read or decoded, both paths logged a warning and printed the ordinary envelope.
The status file kept reading `running` with no loop behind it.
After delivery the pid file was retired, so the next waiter saw a free lock, no pid file and no envelope, and started a fresh loop on a run whose last step had failed.

## What changes

- `internal/shedverbs/loop.go`: a new `unrecordedStopError` renders the error of a stop the status file does not record.
  It opens with the write's error and names the status file and the loop log.
  Its way forward sends the stop to the run's parent before any re-run of `lym shed step <run> --until-stop`,
  and it ends with the error the status file would have recorded.
- `runLoop` uses that text as the envelope's error and as the stop's detail when the write fails.
  It also clears the stop's transient class, in the envelope and in the detail, so neither the loop nor its driver re-steps the failure by class.
  For an interrupted stop, the step's interrupted record under the steps directory carries the same text.
- `loopExitStop` in `internal/shedverbs/loopwait.go` does the same for a dead loop's `loop-exited` stop, both in the envelope and in the in-flight step's interrupted record.
- The package doc in `internal/shedverbs/doc.go` states the hard stop for the loop's failure stops and the dead-loop stop.

## Design decisions

- The stop kind stays as it was (`error` or `interrupted`).
  What makes the stop hard is its error text and the cleared transient class, so a driver reading the envelope learns the status file does not record the stop.
  The loop's stop vocabulary is a closed set its drivers read, and adding a value would widen that contract.
- The write's warning stays in the trace as well, since the trace is where a read of the loop's own log looks.
- A dead loop whose stop could not be written is still written as its envelope and delivered, as before.
  The delivered record keeps the hard stop on disk under the loop's id.

## Tests

- `TestLoop_FailureStopLeavesStatusFailedUnlessBusy` gains a case where the child corrupts the status file and fails with a driver-bounded transient class.
  The envelope's error must open with the write's error and end with the way forward and the original error.
  The transient class must be empty, and the status file must be left as found.
- `TestUntilStop_DeadLoopStopsLoopExited` gains a case where a dead loop's status file is corrupt.
  Its `loop-exited` envelope must carry the same hard-stop error around the interrupted text.

Both cases fail on the code before this change, whose envelopes carry only the unrecorded stop's own error.

## Merge danger

**Door:** two-way
**Blast radius:** shed
