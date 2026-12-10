---
verdict: APPROVED
findings:
  - id: F1
    carries: F1
    severity: MEDIUM
    class: design
    location: internal/boardengine/sync.go#commitDirty
    summary: "The arbiter's ruling arbiter-r1-97a875 on F1 orders the board write lock bounded for the board pusher, but commitDirty still takes it with flock.AcquireWriteLock, which blocks without bound, so PusherSync can still park forever behind a stuck holder of the board write lock; the change description's Design decisions bullet still says the write lock stays as it is."
    fix: "In internal/boardengine/sync.go, give commitDirty a lockWait time.Duration parameter and pass syncBoard's lockWait to it from the step closure. In commitDirty, when lockWait is fabriclayout.LockWaitUnbounded keep flock.AcquireWriteLock; otherwise call flock.AcquireWriteLockWithin(lockPath, lockWait) (exported from internal/lock, returns (*FileLock, bool, error)), and when it reports not acquired return fmt.Errorf(\"%w: board write lock %s is still held after %s\", fabricengine.ErrPushLockBusy, lockPath, lockWait). coalescePush returns a step's error unwrapped, so fabricengine.IsPushOwed reads it as owed. Sync keeps its unbounded wait. In internal/boardengine/sync_integration_test.go add a step to TestSync_Scenario's steps that holds the write lock (lock.AcquireWriteLock on the path fabricengine.BoltLockPath(f.boardPath, writeLockFile) returns), writes a board file, calls New(Config{Path: f.boardPath, PushLockWait: 50 * time.Millisecond}).PusherSync(), and asserts errors.Is(err, fabricengine.ErrPushLockBusy) and fabricengine.IsPushOwed(err), with the bare remote's head unchanged. In _lym/landing/summary.md under ## Design decisions, replace the line saying the board write lock is held only for the length of one board write with one saying the board pusher's wait for the board write lock is bounded by the same wait as its push lock, and add the new step under ## Tests. Leave pauserecord.Admit and the push-round lock as they are, as the ruling accepts. Unverified: that the new step fails once the bounded acquire is reverted."
prior:
  - id: F1
    status: open
    answer: "Ruled in scope, and arbiter ruling arbiter-r1-97a875 settles the remedy: bound the write lock, accept the gaps of Admit and the push-round lock. commitDirty still blocks without bound, so it is carried as design."
  - id: F2
    status: resolved
    answer: "SettleOwedPush runs after the pushes in internal/configcli/hubwide.go (newHubCommit and reconcileDefaultLayer), internal/fabriccli/shortname.go and the heal in internal/fabriccli/fabric.go, each on the pushed board checkout. fabriccli is exempt from the fabric import bar."
  - id: F3
    status: resolved
    answer: "settleOwedPush reads the entry before the level check and removes it under pushledger.Update only while FirstOwed and LastAttempt still match."
  - id: F4
    status: resolved
    answer: "Sync calls SettleOwedPush, which logs and returns nothing, so a landed push never fails over a stale ledger entry."
  - id: F5
    status: resolved
  - id: F6
    status: resolved
    answer: "The ledger seed and assertion now sit in stepSyncDirtyBoardCommitsAndPushes, and the separate step is gone."
  - id: F7
    status: resolved
    answer: "The two-line split keeps the proposed content within the line limit."
---

### [MEDIUM] The board pusher still waits without bound on the board write lock

**Location:** `internal/boardengine/sync.go#commitDirty`

**Issue:** The goal asks that a board pusher never waits unbounded on a lock or gate.
The arbiter's ruling on F1 names the one wait left to bound, the board write lock in `commitDirty`, and accepts the other two.
`commitDirty` still calls `flock.AcquireWriteLock`, and `syncBoard` passes its `lockWait` only to `bolt.Sync`, so `PusherSync` bounds the push lock and then blocks on the write lock for as long as any holder keeps it.
The change description's Design decisions still argue that this lock may stay as it is, which the ruling overrides.

The rest of the round's changes hold:
every push of the board's checkout outside the pusher now settles the ledger entry,
the settle is guarded against a re-mark after its level check,
`Sync` no longer fails a landed push over the ledger,
and the `nextDue` fix carries a `Root-Cause:` trailer that names the defect the diff removes.
