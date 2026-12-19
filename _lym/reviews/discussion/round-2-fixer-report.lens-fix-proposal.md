```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal lens: testing whether the F11 change it carried out as proposed holds up.

Findings:

- **LOW.** Concerns the decision record, D9 body ("Only the rewrite step waits its `ReexecLockWait` out, … so it sets a wait of at most 500 ms") and the matching criterion clause ("no test in `internal/dobbyengine` sets a lock wait above 500 ms that its step waits out").
  - Summary: the proposal keeps a race in the rewrite step, and the only reason it gives for the 500 ms cap is cost. The fix's own Rationale now says that cost does not count.
  - Evidence: the new Rationale says "a lock wait polls in a `select` on a timer, which `PATTERN-test-speed` leaves uncounted", and `pattern/PATTERN-test-speed.md:368` agrees. The rewrite step's wait is that same timer poll (`oslock.go:62`, flock `tryCtx` `select` on `time.After`), so it adds nothing to the package's `tier0` sleep time. Its only cost is the wall time of one subtest marked `t.Parallel` (`loop_test.go:440`), and that overlaps the other subtests.
  - Case: a hold of about 100 ms under the 500 ms cap leaves at most 400 ms of slack. If the rewrite goroutine runs more than about 400 ms late, the rewrite lands after the wait. `Run` then posts the notice, and the step fails (the D9 text now says so). A wait of a few seconds with the same 100 ms hold would widen that slack at the cost of a few seconds of overlapped wall time, not counted sleep.
  - The fix is right to state the failure side. But the bound it keeps has no reason left in the record, and the fix itself took that reason away.
  - The other parts of the proposal held when I tested them:
    - A start misread as fresh still refuses before the 100 ms release, because the fresh-start wait is set below the hold. So the one-minute release wait opens no false pass.
    - A release that never lands blocks for at most the one-minute wait. That matches the harness's `time.Minute` context (`loop_test.go:182`).
    - The new criterion still bars a refusal step from waiting out more than 500 ms.
    - The Rationale's two fresh-start citations are right: `:192` has no record, and `:481` has other ticks, so both wait `lock.ProbeGrace`.

I made no further tool calls and created no throwaway repositories.
