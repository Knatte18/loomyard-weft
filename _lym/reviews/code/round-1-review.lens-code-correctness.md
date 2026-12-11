```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each branch the diff adds or changes, step by step.

**Branches run**
- `runLoop` error stop, write fails with a decode error (status file `{`, child error with transient `board-claim`, `LeavesToDriver` = DriverBounded): `errText` is wrapped, `transient` is cleared and `res.full["transient"]` becomes `""`. `res.full` is non-nil because `stepUntilStop` returns `LoopStopError` only when `res.full != nil` (loop.go:470-486). The envelope's `transient` is `""` and `stopDetail` gets an empty transient. **Correct.**
- `runLoop` interrupted stop, write fails: `transient` is already `""`, and `interruptedRecord` replaces `res.full` with `stepErrFields(KindInterrupted, "", …)` (step.go:192-202), so the class is empty by construction. The steps-dir record carries the wrapped text. **Correct as text.** The driver effect is in finding 1.
- `runLoop` write fails with a readable status (lock-acquire error, MkdirAll error, `UpdateJSON` write error): the envelope's error carries the hard-stop text. `after` still reads running with the row's producer, so `loop.interrupt_policy` is that row's policy. **Not correct for the goal**, see finding 1.
- `runLoop` with no status file (the child deleted it): the write error is "status file … does not exist; Shed never seeds one". The wrapper says "status file X does not record it". **Acceptable.**
- `runLoop` with `failed.Busy` or `NotRunning`: err is nil, so the path is unchanged. **Correct.**
- `loopExitStop` write fails on a decode error (dead loop): `errText` is wrapped and used in `interruptedRecord` and in the envelope. The step's transient is `""` by construction (loopwait.go:740). The busy branch is unreachable with err non-nil because Busy returns a nil error. **Correct.**
- `loopExitStop` for the teardown mark: wrapped text, then the envelope is printed and no record is kept. **Correct.**
- `loopExitStop` `obj.Detail`: it stays the dead-loop detail and does not mention the unrecorded write, while `runLoop`'s detail does. **Minor inconsistency** (finding 3).
- `unrecordedStopError` with empty `Loop.LogPath`: the text reads "and the loop log  before". The loop always has a `LogPath`, so the case doesn't arise. **Not a defect.**
- Next waiter after delivery, decode case: the fresh loop's top read hits `state.ErrDecode`, which makes a status stop with no re-step (loop.go:439-451), so nothing re-runs the row. **Safe.**
- Next waiter after delivery, non-decode write failure: the status reads running, the pid file and envelope are retired, and the fresh loop steps the row again. **Same failure as before the fix**, see finding 1.

**Findings**

1. MEDIUM, design. `internal/shedverbs/loop.go:311-319` and `internal/shedverbs/loopwait.go:687-690`. When the failed write errs while the status file stays readable and running, the stop is still re-stepped by the Go driver. The envelope keeps `kind: interrupted` and the row's `loop.interrupt_policy`, which comes from `after.CurrentProducer`. Every loom row but Weave maps to reinvoke. `decideDrive` therefore picks "an interrupted step under the reinvoke policy: re-step" up to `driveRepairCap`. That starts a fresh loop on a status still reading running, so the "hard stop" is a text change the driver never acts on. The error-kind stop with a cleared class goes to the tackler the same way. The non-decode errors are the lock-acquire, MkdirAll and `UpdateJSON` errors.
   Evidence: `internal/sheddriver/driverules.go:337`, `internal/loomshed/interruptpolicy.go:17`, loop.go:341-347, `internal/shedengine/failedstop.go:46-55,79-101`.
2. LOW, consistency. `internal/shedverbs/loop.go:316-318`. Clearing `res.full["transient"]` changes only the in-memory map. The child's own step record at `res.path`, which the envelope's `envelope_path` points to, still holds the old transient class and the unwrapped error. A reader of that record, such as the arbiter request the driver builds from `stop.EnvelopePath`, sees a class the envelope says the stop does not carry.
   Evidence: loop.go:640 (`res.full` decoded from the record at `path`), `internal/sheddriver/arbitrate.go:145`.
3. LOW, consistency. `internal/shedverbs/loopwait.go:692-700`. `loopExitStop` puts the unrecorded-stop text in the envelope's error but not in `loop.detail`. `runLoop` puts it in both, through `stopDetail(errText, …)` at loop.go:363. A driver that reads `loop.detail` for a dead loop's stop does not see that the status file was not written.
   Evidence: loopwait.go:695, loop.go:363.

Tool calls:
- Read `stepErrFields` and `shortStepErrFields` in `internal/shedverbs/step.go`, to confirm the transient key of the interrupted and short error envelopes. My context did not hold these definitions.
- Read `shedarbiter`'s stop envelope struct, the driver's `EnvelopePath` uses and the `InterruptPolicyFor` wiring, to check who reads the step record's transient and which policy an interrupted stop gets. My context did not hold these readers.

I created no throwaway repositories.
