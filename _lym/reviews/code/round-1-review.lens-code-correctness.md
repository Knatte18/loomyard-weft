```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the `spawn_test.go` diff, the unreadable-wait-record subtest of `TestStartCapture`.

**Per function and branch: the case I ran, and whether it is correct**

1. **Spawn seam closure** (`spawn_test.go:306-310`)
   - Case: one spawn. It writes the queued wait record and sets `waitPath` and `badPath` on the StartCapture goroutine. The callback reads both later on that same goroutine, so the two need no synchronisation. Correct.
   - Failure case: `writeQueuedWait` fails. It reports through `t.Errorf` and `waitPath` stays `""`. Every read then finds the child not queued, so the window of an hour runs. `startCaptureBounded` fails the test after 10s, so the failure is reported and bounded. Correct.

2. **Queued branch** (`spawn_test.go:331-338`)
   - Case: first queued read. This is the poll path with previous false; `ReadWaits` finds the live record, and `queuedReads` becomes 1, so the branch returns. Correct.
   - Case: second queued read. This is the window path with previous true; `queuedReads` becomes 2 and the bad record is written after this read returned queued. The next read is the first that fails. Correct.
   - Failure case: the write of the bad record fails. It reports through `t.Errorf`; the child then stays queued while the checks double to the 30s ceiling, and the 10s bound fails the test. Reported and bounded. Correct.
   - Boundary: a third or later queued read cannot happen. Every read fails until both records are removed, and after the removal reads return `queued=false, err=nil`, which matches no case. Correct.

3. **Error branch** (`spawn_test.go:316-330`)
   - Case: first failed read. `queuedForSlot` returns previous=true, the callback raises no error, `failedReads` becomes 1 and it returns. `awaitStart` sets `readFailures` to 1 and keeps the child queued (`spawn.go:237`). Correct.
   - Case: second failed read. `failedReads` becomes 2, so the callback removes the bad record and the wait record, then writes the running record with the child's pid. `readFailures` is 2, below `maxQueueReadFailures` (3), so the child stays queued. The next loop pass finds the record and returns `startRecorded` before any third read. Correct.
   - Failure case: a remove fails. It reports through `t.Errorf`; when the bad record survives, later reads keep failing and the third drops the child. The poll after that then reads with `!queued` and hits the assertion as well. The test still fails and the error is not swallowed. Correct.
   - Assertion: `!queued` on a failed read only happens on a poll after the child was dropped (previous false), which is the regression the subtest's name rules out. Correct.

4. **Determinism.** Every file change happens on the StartCapture goroutine inside `queuedForSlot`'s callback, after `ReadWaits` returns. So the outcome of each read is fixed by the callback before it, and no sleep, goroutine or timer race is left. The window of an hour never fires as a missed start, and the 1ms poll and doubling waits only change when reads happen, never what they see. Correct.

**Findings:** none.

Outside my lens: the subtest no longer detects a regression where `maxQueueReadFailures` is 2. The second failure would drop the child, but the running record is already written, so the subtest still passes. That makes the change description's line saying two failed reads in a row are still checked an overclaim, which is for the handler to weigh.

**Tool calls:** none.
