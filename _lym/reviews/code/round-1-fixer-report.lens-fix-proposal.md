```yaml
lens: fix-proposal
outcome: reported
```

Fix-proposal check of the findings fixed as proposed: two findings, one of them blocking.

**BLOCKING: the F2 retry holds passes on every timer tick while the re-exec keeps failing** (`passpanic.go` `reexecForPanic` and `panicReexecDue`; `loop.go` `tick`)
- A failure sets `panicReexecRetryAt = now + d.probe`.
- `loop()` calls `reexecWhenIdle` and only then sleeps `max(wait, d.probe, wakeFloor)` (`loop.go:831-838`). So the next timer tick always has `now >= retryAt`.
- That tick sets `passesHeld = true`, starts no pass, retries, fails and pushes `retryAt` another probe out. The same happens on every later timer tick.
- With a lasting failure (`errNoExecutable`, a removed or broken binary), probe ticks start no pass, first pass or parked resume again. Only a watch event that wakes the loop inside the interval gets one through.
- The reviewer's proposal ("now plus `d.probe`") is wrong for this loop. The code before the fix did release the passes, so this is a regression.
- The new test does not catch it: it calls `reexecWhenIdle` directly and never ticks after the interval to check that a pass starts.
- A sound change leaves at least one timer tick unheld between attempts, for example a retry delay of several probe intervals, with a test that drives ticks under an always-failing `Reexec` and sees a pass start.
- `doc.go`'s new loop bullet ("no pass starts till then") also omits the release after a failure.

**LOW: F6's send-before-log drops the guarantee that the stack is logged before the re-exec** (`inprocess.go`, the catcher)
- `RunPassInProcess` can now return while `logger.Error` is still running. The dobby can then read the exit, find nothing else in flight and exec, which ends the logging goroutine.
- The halt notice sends the reader to that stack in the trace log.
- The window is narrow, since a tick runs before the exec.
- Logging first and then sending, with the non-blocking read waiting on a "panic started" flag set ahead of the log, would keep both orderings.

F5, F7, F8, F9 and F10: no breakage found.

No further tool calls and no throwaway repositories.
