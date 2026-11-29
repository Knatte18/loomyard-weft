---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "Timed the verb's steps rather than the whole verb, with the push locks held inside the test process instead of by another process. A post to a live agent and a cold creel-daemon start were not timed; the one-second backoff is left unchanged on a reading of the connect code."
  - id: F4
    disposition: fixed-differently
    reason: "Held the push locks inside the test process (the same file locks another process takes) and queued a board pull and a weft pull behind them, since the held push locks alone do not delay the old code. The notify figure covers listing the live strands only, as the test hub has no live agent."
  - id: F5
    disposition: fixed-differently
    reason: "The proposed wait on the weft tracking ref would pass on the old order: the pull's anchor check fetches the weft before the replay reaches its locks. The test waits on the lock-wait test seam instead, which the replay's push-lock wait now goes through."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "Waiting on the tracking ref can pass before the retry has reached its write-lock try. The test waits on the lock-wait test seam at the retry's push-lock wait, then asserts the ref has reached origin and the board write lock is free."
---

# Round 1 fixer report

F2 is a `decision`-class finding held by the parent.
No ruling on it reached this round.

## Changes

Commits `61f17e776` (F1, F5), `b8bfe2993` (F6, F7, F8) and `a6c16947e` (self-check fixes).

- **F1:** the merge flow has a new `FieldMergeFetch`, asked before the write lock for a merge into its target.
  `fetchForSync` fetches there and `readSync` only classes under the lock.
  The merge docs and the package doc follow.
  Two rows in `TestMergeFlows` pin the fetch ahead of the locked reads.
- **F3, F4:** `_lym/landing/summary.md` has a `Timings` section, and `lym loom validate-description` passes.
  The figures come from a temporary test, removed after the runs.
  For the "before" figures, `bolt.go`, `pull.go`, `pushclassified.go` and `doc.go` of `internal/fabricengine`
  were checked out at `25108256e` in this worktree, then restored from `HEAD`.
  With the pulls queued, the records commit and the board copy each took 7.0 s before and at most 22 ms after.
  The summary quotes the first pass after the change (7 ms and 1 ms).
- **F5:** `TestPull_ReplayWaitsOnThePushLockWithoutTheWeftWriteLock`.
- **F6:** a weft row in `TestPushFailureClasses` and the board test below hold the second push in a `pre-receive` hook
  on the bare origin and assert the write lock is free.
  The hook runs under the hermetic git setup, which was the fact the fix left unverified.
- **F7:** the docs of `retryBoltPush` and `Bolt.PushRecorded` state the fetch-before-deferral order.
- **F8:** `TestBolt_PushRecordedRetryHoldsTheBoardWriteLockForTheReplayAlone`.

The new tests were each seen failing:
the weft pull and weft push tests with the write lock taken early or held across the push,
and the board test both against the old retry and with the write lock tried before the push-lock wait.
The two `TestMergeFlows` rows were not run against the old flow.

The last gate, `lym gate test --tier 0 --tier 1 ./internal/fabriccore ./internal/fabricengine`, passed with no failures.
No other package or tier was run.

## Self-check

- fix-code-correctness, MEDIUM, the board retry test could pass by timing: fixed as proposed.
- fix-consistency, LOW, the `lockWaitWaiters` comment: fixed, and the seam is renamed to `AwaitLockWaitForTest`.
- fix-consistency, LOW, the timings table header on the notify row: fixed.
- fix-consistency, LOW, the summary's quote of the package doc and its split bullet list: fixed.
- fix-proposal, LOW, `PushRecorded`'s doc overstated a failed fetch: fixed.
- fix-proposal, LOW, the notify "before" figure was not taken under the held lock: fixed in the summary.
- fix-affected-set: no findings.
  It left unchecked the callees of some weft write-lock holders
  (`anchorchange.go`, `anchormarker.go`, `addanchor.go`, `remove.go`, `commit.go`)
  and the write closures run under the board write lock.

## Disputed

None.

## Deferred

None.

## Rulings

None.
