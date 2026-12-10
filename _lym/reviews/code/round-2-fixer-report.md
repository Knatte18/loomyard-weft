---
dispositions:
  - id: F1
    disposition: fixed
---

# Round 2 fixer-report

## Changes

- **F1 (fixed as proposed), commit `67a120927`.**
  `internal/boardengine/sync.go`: `commitDirty` takes `lockWait`, which `syncBoard`'s step closure passes.
  It takes the write lock through the new `acquireBoardWriteLock`.
  With `fabriclayout.LockWaitUnbounded` that helper keeps `flock.AcquireWriteLock`;
  otherwise it calls `flock.AcquireWriteLockWithin`.
  A lock still held after the wait returns `fmt.Errorf("%w: board write lock %s is still held after %s", fabricengine.ErrPushLockBusy, ...)`.
  `Sync` keeps its unbounded wait.
  The docs of the file header, `PusherSync` and `syncBoard` name the write lock.
  `internal/boardengine/sync_integration_test.go`: new `TestSync_Scenario` step `PusherSyncLeavesThePushOwedWhileTheWriteLockStaysHeld`.
  It holds the write lock, writes a board file and calls `PusherSync` with a 50ms `PushLockWait`.
  It asserts `ErrPushLockBusy`, `IsPushOwed` and an unchanged bare-remote head.
  `_lym/landing/summary.md`: the Design decisions line now says the pusher's wait for the board write lock is bounded by its push-lock wait, and the new step is listed under Tests.
  `lym loom validate-description` passes.
  - Red-check: I replaced the `lockWait == fabriclayout.LockWaitUnbounded` condition with `true`.
    The new step then hung in `acquireBoardWriteLock` until `-timeout 30s` panicked (tier1 gate, exit 1).
    After the restore, `git diff` is empty.
  - Gate: `lym gate test --tier 1 ./internal/boardengine -- -run TestSync_Scenario`: 8 passed, 0 failed, 0 skipped.
- **Self-check fixes, commit `6aaf2d860`.**
  - The `Config.PushLockWait` doc (`internal/boardengine/config.go`) now says the wait also bounds the write lock.
  - The `ErrPushLockBusy` doc (`internal/fabricengine/pushanchored.go`) now covers a lock the push step takes.
  - The bounded-wait bullet under `## The change` in `_lym/landing/summary.md` now says the same wait bounds the write lock.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, stale `PushLockWait` doc: fixed.
- fix-code-consistency, LOW, the summary's `## The change` bullet leaves out the write-lock bound: fixed.
- fix-proposal, LOW, the `ErrPushLockBusy` doc is limited to the push lock: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None reached me this round.
The arbiter's ruling arbiter-r1-97a875, which the review carries in F1's fix key, was applied as F1.
