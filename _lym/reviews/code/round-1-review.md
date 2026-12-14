---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/loomcli/aheadwiring.go#aheadOfSetter
    summary: No test fails if aheadOfSetter stops routing SetAheadOf through writeThroughDeferredPush, and no test pins the premise that a SetAheadOf made again with no change pushes the commit a deferred push left standing.
    fix: "Add one row or assertion to an existing broad test that drives the real setter on a hub fixture, such as the board-backed subtests in internal/loomcli/readsfamily_ahead_test.go that call board.SetAheadOf and aheadCheckDeps: leave the board one commit ahead of origin with the mark already set to the same list, call the setter's SetAheadOf again, and assert that the Bolt has nothing unpushed afterwards. Unverified: whether that fixture can produce a held-write-lock deferral or a commit left ahead of origin without a new kit helper; if it cannot, pin only the no-change re-write pushing a standing commit, which is the premise both the retry and the board-push class rest on."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/shedengine/transient.go:32
    summary: "The TransientBoardPush doc says a re-step makes the write again, which pushes the commit that stands; for Ahead-Check's set of the mark, a re-step instead commits a clear in startOver, reruns the check session and sets the mark anew."
    fix: "Reword the second line of the TransientBoardPush comment so it holds for every producer reaching the class, for example: The lock passes by itself, and a re-step's next board write pushes the commit that stands. Keep the first line."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: internal/loomcli/aheadwiring.go:172
    summary: "The writeThroughDeferredPush comment says a board lock is held only while another board push runs; the lock whose hold defers the push is the board write lock a push's replay tries, which every board write and every pull-first write also holds, and the replay also defers on an uncommitted change on a replayed path."
    fix: "Replace the line at internal/loomcli/aheadwiring.go:172 with a statement that holds: the board write lock that defers the push is held only for the span of another board write or pull, so it passes by itself."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/aheadwiring.go:176
    summary: writeThroughDeferredPush sleeps up to three 10-second waits through time.Sleep and reads no context, so a cancelled or interrupted row keeps waiting and then fails with a board-push transient error instead of its cancellation.
    fix: "Give the retry a way to stop on cancel without changing the seam's signature: make the sleep argument return a bool, false once the run is cancelled, and have aheadOfSetter pass a wait that selects on a timer and a done channel it can reach; when the wait reports a cancel, return the last write's error at once. If no context or done channel reaches aheadOfSetter (unverified: lymcwd.Location carries none), keep time.Sleep and state the bounded worst-case wait in the writeThroughDeferredPush comment instead."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md
    summary: The change description presents the board-push class as the plan-ahead rows' outcome, but shedtransient.Class matches every ErrPushDeferred, so Finalize's done mark through MarkTaskDone and SetStatusPushed now ends as a transient-stop the loop re-steps, where it was a producer-hard-failure; the description never says so.
    fix: "Add a bullet under `## What changes` or `## Design decisions` in _lym/landing/summary.md stating that the class covers every board write whose push stays deferred, Finalize's done mark included, which the loop now re-steps once instead of failing hard."
---

### [MEDIUM] The retry's wiring and its premise are unpinned

**Location:** `internal/loomcli/aheadwiring.go#aheadOfSetter`
**Issue:** `TestWriteThroughDeferredPush` drives the helper with a fake write, so it fails on no change to `aheadOfSetter`: dropping the helper from the setter, which is the whole fix for the reported halt, breaks no test.
The fix also rests on a premise in `internal/boardengine/board.go` `writePushed`: a `SetAheadOf` whose store reports no change still pulls and then runs `pushOwnerCommit`, so the commit a deferred push left standing goes out.
I traced that premise and it holds today (`PullThenCommitWritten` waits for the push and write locks and replays the standing commit, then `pushOwnerCommit` pushes), but no test pins it, and the reported failure broke this exact path.
Under the rubric's test-economy rule this is MEDIUM at most.

### [LOW] The board-push class comment overstates what a re-step does

**Location:** `internal/shedengine/transient.go:32`
**Issue:** For Dependency-Await the re-step reaches the same `SetAheadOf(nil)`, finds no change and pushes, as the comment says.
For Ahead-Check's set in `writeVerdict` (`internal/loomshed/aheadcheck.go:490`), the re-step's `Call` runs `startOver` first, which clears the mark as a new commit while the record holds a verdict (`aheadcheck.go:345`), then reruns the dependency read and the check session before setting the mark.
The standing commit does go out, but through a different write.

### [LOW] The retry comment names the wrong lock holder

**Location:** `internal/loomcli/aheadwiring.go:172`
**Issue:** `retryBoltPush` in `internal/fabricengine/pushclassified.go` defers when `lock.TryAcquireWriteLock` on the board write lock fails, or when a replayed path holds an uncommitted change.
The board write lock is held by every board critical section and by `PullThenCommitWritten` across its replay and writes, not only by another push.
The conclusion that the hold passes by itself still holds; the stated reason does not.

### [LOW] The retry wait ignores cancel

**Location:** `internal/loomcli/aheadwiring.go:176`
**Issue:** The seam is `func(slugs []string) error` and the setter passes `time.Sleep`, so under a cancel the row can wait roughly 30 seconds more, plus each write's own one-second push retry.
The call sites in `internal/loomshed/dependencyawait.go` and `internal/loomshed/aheadcheck.go` check no cancel after a failed `SetAheadOf`, so the stop is recorded as a `board-push` transient failure rather than as the interrupt.
The wait is bounded, so it breaks no rule of `PATTERN-daemon-wakeups`.

### [LOW] The change description omits the class's reach into Finalize

**Location:** `_lym/landing/summary.md`
**Issue:** `internal/loomcli/landingdeps.go` `MarkTaskDone` calls `SetStatusPushed`, whose `writePushed` path returns `ErrPushDeferred` from `afterOwnerPush`.
`internal/landingshed/finalize.go` `markTaskDone` returns it wrapped, and the shed's classifier (`internal/shedbuild/newshed.go:96`) now marks it `board-push`, so the loop re-steps Finalize once.
That behaviour fits the goal and `markTaskDone`'s own comment, so the code is not at fault.
The description says only that other pushed writes keep their timing, and a reader of it would not learn that their failure class changed too.

## Rejected

- code-scope's LOW `scope` finding, that classing every `ErrPushDeferred` is unrequested scope: the goal asks that a deferred push that still cannot go out be classed transient, and the class follows the error, not the row. The Finalize re-step is safe (`markTaskDone`'s comment already expects the driver to re-step the landing), so the only real defect is the description's silence, kept as F5.
