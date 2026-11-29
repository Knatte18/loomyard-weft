---
verdict: APPROVED
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: design
    location: internal/fabricengine/bolt.go#pullLocked
    summary: "The board lock order is now push lock then board write lock (pullLocked), and the weft order push lock then weft write lock (lockWeftForReplay in internal/fabricengine/pull.go), with both waits unbounded. A process built at the review base takes the write lock first and then waits without bound on the push lock, in Bolt.pullFirst, lockWeftForReplay and retryBoltPush. So an old long-lived process, such as a dobby's board pull or a background pusher's retry, and a new one can each hold one lock and wait forever on the other. _lym/landing/summary.md's Merge danger section still reads two-way and fabric and names no such window."
    fix: "Make the new side unable to deadlock against either order. In internal/fabricengine/bolt.go#pullLocked, once the push lock is held, take the board write lock with lock.TryAcquireWriteLock (already used in internal/fabricengine/pushclassified.go). When the lock is held elsewhere, release the push lock, wait, and start again from the push-lock acquire. Do the same in internal/fabricengine/pull.go#lockWeftForReplay for weft.write.lock, releasing through the releasePush that holdPushLock returns. The wait between tries backs off and wakes at most once a second, per PATTERN-daemon-wakeups, while holding neither lock and while still admitted through the pause gate. Unverified: whether this wait counts as one an agent blocks on and must therefore take its cap from the keep-warm resolver; read pattern/PATTERN-daemon-wakeups.md before choosing the cap. Add a row to TestBolt_PullThenCommitWritten in internal/fabricengine/boltpullfirst_integration_test.go that holds board.lock, starts the pull, and asserts with LockFreeForTest that lym-push.lock is free while the pull waits. Then release board.lock and assert that the write lands. If the fixer keeps the unbounded wait instead, state in the Merge danger section of _lym/landing/summary.md that every running lym process on a hub must be restarted together after this lands, and set the Blast radius line to the one word hub, since a deadlock stalls every board and records writer there."
prior:
  - id: F1
    status: resolved
    answer: The merge flow asks FieldMergeFetch with before(...) ahead of every locked read, fetchForSync runs the best-effort fetch outside the lock, readSync only classes under it, and doc.go's merge lines say the fetch precedes the lock.
  - id: F2
    status: open
    answer: Ruled in scope by the parent, and neither option was taken. pullLocked and lockWeftForReplay still block without bound on the write lock while holding the push lock, and the Merge danger section is unchanged. Carried as F1 with class design.
  - id: F3
    status: resolved
    answer: "The verb's lock waits now meet only local holders: board.lock and the weft write lock are no longer held across a fetch or a push-lock wait on any path read, and the timed steps (7 ms commit, 1 ms copy, 2 to 4 ms listing) bear out a return well under a second, leaving the creel-start backoff as the one second the summary names."
  - id: F4
    status: resolved
    answer: The change description now carries before and after figures per step with the push locks held and pulls queued behind them. It states that the post to a live agent was not timed because the test hub has none.
  - id: F5
    status: resolved
    answer: TestPull_ReplayWaitsOnThePushLockWithoutTheWeftWriteLock waits on the lock-wait seam, which lockWeftForReplay's push-lock wait now goes through. On the old order the seam never fires and the write lock is held, so the test fails there.
  - id: F6
    status: resolved
    answer: Both retries have a row that holds the replayed push in a pre-receive hook and asserts the write lock is free. The board row is TestBolt_PushRecordedRetryHoldsTheBoardWriteLockForTheReplayAlone and the weft row is TestPushFailureClasses/AWeftReplaysSecondPushRunsWithTheWriteLockFree. Both pass in tier1.
  - id: F7
    status: resolved
    answer: retryBoltPush's and PushRecorded's doc comments now say a failed fetch precedes the write-lock try and is a failed push even while the lock is held.
  - id: F8
    status: resolved
    answer: The board retry row waits on the seam at the retry's push-lock wait, then asserts the tracking ref reached origin and board.lock is free. On the old order neither holds.
---

### [MEDIUM] A process built at the review base and one built from this tree can deadlock on the inverted lock order

**Location:** `internal/fabricengine/bolt.go#pullLocked`, and `internal/fabricengine/pull.go#lockWeftForReplay`

**Issue:** Carried from round 1's F2, which the parent ruled in scope.
The new board pull holds `lym-push.lock` and waits without bound on `board.lock`.
The base build's `Bolt.pullFirst` path and its `retryBoltPush` hold `board.lock` and wait without bound on `lym-push.lock`.
The same inversion holds on the weft between the old and new `lockWeftForReplay`.
`lock.AcquireWriteLock` has no timeout, so such a pair hangs until one process is killed.
Long-lived processes, such as a dobby's board pull and background pushers, keep running the binary they started with.
The window is therefore real for as long as any of them outlive the rebuild.
Inside this tree alone the order is consistent.
I read every blocking acquire of `board.lock`, `lym-push.lock`, `weft.write.lock` and `fabric.push.lock` in `internal/fabricengine`, `internal/boardengine` and `internal/heddle*`, and found no holder of a write lock that then blocks on its push lock.

## Rejected

- The deadlines in the new tests: 30 s on the lock-wait signal and 20 s in `requireReachedBefore`.
  Each bounds a passing path's git work, so PATTERN-test-speed's rule against a bound a loaded machine can reach applies.
  In the tier1 run here, the rows that use them finished in 1.4 to 1.7 s under parallel load, so each bound has more than a tenfold margin, and I do not judge it reachable.
  A minute would match the background's wording, but that is not a defect worth blocking an incremental round on.
- `PushRecorded`'s new line says a fetch that keeps failing over the push backoff is a failed push.
  A fetch failure that `gitexec.IsTransportFailure` names is classed `OutcomeTransportFailure` and recorded after one retry, not over the backoff (`judgeRetry` in `internal/fabriccore/pushside.go`).
  The point the line exists for, that a failed fetch is a failed push even while the lock is held, is right.
  In an incremental round this is below the bar for a new finding.
- The 10 s poll deadline in the `TestBolt_PullThenCommitWritten` row for a held push lock comes from the round-1 commit, not a hunk this round changed.
- Merge (`mergeRun`, `FieldMergeFetch`): no path runs the code-side fetch under the weft write lock now.
  An upstream that moves between the fetch and the locked reads is no defect.
  `readSync` classes against the tracking ref as it stands under the lock, the sync only fast-forwards, and the guard has already refused a diverged side.
- The diff adds no production wait loop, so the once-a-second wake rule has nothing new to apply to.
  The loop in the pre-receive hook is test fixture code.
- The new and changed tests in `pull_integration_test.go`, `boltpullfirst_integration_test.go` and `pushclasses_integration_test.go` each fail on the old behaviour.
  On the old order, the seam never fires on an unhooked acquire, the write lock is held across the push, or the tracking ref never moves while the push lock is held.
  Each test's cleanup releases every lock and hook it holds, so a failing run does not hang.
  All of them passed in `lym gate test --tier 1 ./internal/fabricengine` with a `-run` filter naming them.
