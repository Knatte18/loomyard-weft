# Card 9 — dobby-loop-daily-flows

**Create:**
- `plan:internal/dobbyengine#TestLoopFlow_LocksWakesReexecsCatchesUpAndExits` -> `func TestLoopFlow_LocksWakesReexecsCatchesUpAndExits(t *testing.T)`
- `plan:internal/dobbyengine#TestDailyJobsFlow_ExpiresSquashesTrimsTearsDownAndClears` -> `func TestDailyJobsFlow_ExpiresSquashesTrimsTearsDownAndClears(t *testing.T)`
- `plan:internal/dobbyengine#loopLockHold` -> `const loopLockHold = 100 * time.Millisecond`
- `plan:internal/dobbyengine#releaseLoopLockAfterHold` -> `func releaseLoopLockAfterHold(t *testing.T, h *loopHarness) (wait func())`

**Edit:**
- `internal/dobbyengine#TestRun_LockOwnerAndWakeups`

**Delete:**
- `internal/dobbyengine#releaseLoopLockAfterProbeGrace`
- `internal/dobbyengine#loopLockHoldTime`

**Uses:**
- `internal/dobbyengine/doc.go`
- `internal/dobbyengine#newLoopHarness`
- `internal/dobbyengine#loopHarness.run`
- `internal/dobbyengine#holdLoopLock`
- `internal/dobbyengine#writeLoopRecord`
- `internal/dobbyengine#fakeCatchUpDeps`
- `internal/dobbyengine#handOverRun`
- `internal/dobbyengine#newGoneRig`
- `plan:internal/dobbyengine#newRig`
- `plan:internal/dobbyengine#withDailyJobs`
- `internal/dobbyengine#Deps`

**After:**
- `6-dobby-lock-wait`

**Intent:**
Add the loop flow and the daily-jobs flow (D3), and carry the lock rules of `TestRun_LockOwnerAndWakeups` into the loop flow with short, test-chosen waits (D9).

`TestLoopFlow_LocksWakesReexecsCatchesUpAndExits`, `tier0`, runs `Run` through `newLoopHarness`, each step a subtest over its own harness, whose `t.Cleanup` ends any lock hold with the step:

1. Fresh start refused (today `loop_test.go:192` and `:481-499`): a record with this pid and other start ticks, `holdLoopLock` holds the lock, `Deps.FreshLockWait` is 20 ms and `ReexecLockWait` ten minutes;
   `Run` returns `ErrDobbyRunning` within a minute, since a start misread as a re-exec would wait the ten minutes out (the lock wait takes no context),
   rewrites no state, runs no tick, makes no `Locked` call, posts no notice, and writes the refusal line on the log path with rotate false.
2. Re-exec refused (today `loop_test.go:418-437` and `:534-547`): a record with this pid and no ticks, which `ReadsAsReexec` reads as a re-exec, the lock held, `ReexecLockWait` 100 ms and `FreshLockWait` 20 ms;
   `Run` returns `ErrDobbyRunning`, makes no `Locked` call, writes the refusal line unrotated and posts one notice naming `lym beam start`.
3. A re-exec takes a lock released during its wait and owes no full pass (today `loop_test.go:462-479`): `releaseLoopLockAfterHold` releases after `loopLockHold`, `ReexecLockWait` is one minute, `FreshLockWait` 20 ms; `Run` returns nil after one tick that owes nothing and logs `start re-exec`.
4. A re-exec whose record another dobby rewrites during the wait posts no notice (today `loop_test.go:439-460`, the one test of the suppress branch of `postRefusedReexec`): the lock stays held, a goroutine rewrites the record's pid after `loopLockHold`, `ReexecLockWait` is 500 ms and `FreshLockWait` 20 ms; `Run` returns `ErrDobbyRunning` with no notice, and the step asserts the rewrite landed before `Run` returned.
5. A record with this pid and no ticks reads as a re-exec, owes a full pass and gains the ticks (today `loop_test.go:517-532`): released after `loopLockHold`, `ReexecLockWait` one minute, `FreshLockWait` 20 ms.
6. Wakeups and re-exec (today `loop_test.go:262`, `:281` and `:549`), one sub-subtest per behaviour, each over its own harness:
   a burst of five events leaves no event undrained and runs two ticks in all, the start's and the burst's, after the one-second coalescing wait;
   a sleep over a minute between ticks is recorded in the state and owes the next tick a full pass and the one after none;
   and a failed re-exec, over the fake `checkBinary` the failed re-exec subtest of `TestRun_LockOwnerAndWakeups` builds today, writes the before-exec line and the failed line and posts one notice naming the error, and the loop goes on.
7. Catch-up, anchor move and worktree gone: a catch-up owed at start runs before the passes (`fakeCatchUpDeps`, `handOverRun`), a standing move holds the passes, and a gone worktree ends `Run` (`newGoneRig`).

Steps 3 and 5 cost about their hold, since the lock wait polls every 10 ms and returns once the lock frees (`internal/lock/oslock/oslock.go`);
only step 4 waits its `ReexecLockWait` out, at 500 ms, the most any step waits out.
A fresh wait of 20 ms, below the hold, makes a start misread as fresh return before the release or rewrite lands: steps 3 and 5 then see a refusal, and step 4 sees the rewrite after `Run` returned.
The holds are `time.Sleep(loopLockHold)` calls, at most 500 ms each and before a release or rewrite only, as D9 bounds them.
The flow adds about 1.5 s to one `tier0` run.

`releaseLoopLockAfterHold` takes the lock and releases it after `loopLockHold` on its own goroutine, returning a wait for that release, in place of `releaseLoopLockAfterProbeGrace` and its 600 ms `loopLockHoldTime`, which go with their last callers.
In place of the old helper's check that its hold outlasts `lock.ProbeGrace` (`loop_test.go:729`),
`releaseLoopLockAfterHold` fails the test unless `h.deps.FreshLockWait` is nonzero and below `loopLockHold`, checked before it takes the lock,
since a zero field would wait `lock.ProbeGrace`, past the hold, and a start misread as fresh would then pass.
`TestRun_LockOwnerAndWakeups` loses the subtests the flow now holds: the held lock on a fresh start (`:192`), the burst of five events (`:262`), the sleep longer than a minute (`:281`), the re-exec held past its wait (`:418`), the rewrite during the wait (`:439`), the release after the probe grace (`:462`), the fresh start refused after the probe grace (`:481`), the no-ticks re-exec owing a full pass (`:517`), the no-ticks refused re-exec notice (`:534`) and the failed re-exec (`:549`).
Its other subtests stay for the redundancy report of the package's cut card to judge.
A `grep -rn` for each deleted subtest and helper name over `pattern/` and the package's `.go` files finds any citation, which is pointed at the flow step that now holds the rule.

`TestDailyJobsFlow_ExpiresSquashesTrimsTearsDownAndClears`, `tier0`, drives `rig.tick` over `newRig` with `withDailyJobs` across two days on the rig clock:
the first probe tick of a day expires origin's archive tags, squashes the Bolt board branch and trims the build cache once each, a second tick that day runs none again,
a leftover pair is torn down and a kept pair is noticed, and a done run is cleared once its landing is counted.
It asserts each seam's calls and the state record.
It adds about 0.3 s to one `tier0` run.

**ImpactSummary:** test-only; the edited test loses the subtests whose rules the new flow holds, and the two deleted test helpers have no caller left outside those subtests.
