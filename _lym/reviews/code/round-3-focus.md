---
round: 3
focus:
  - "internal/boardengine/sync.go commitDirty and syncBoard: the goal says the board pusher never waits without bound on a lock. Settle whether PusherSync's wait on the board write lock is now bounded by the same wait as its push lock. Also settle whether the timeout error wraps fabricengine.ErrPushLockBusy, so that fabricengine.IsPushOwed reads it as owed, and whether Sync keeps its unbounded wait."
  - "internal/boardengine/sync_integration_test.go TestSync_Scenario: settle whether a step holds the board write lock while PusherSync runs with a short PushLockWait. It should assert an owed ErrPushLockBusy error and an unchanged remote head, and it should fail if the bounded acquire is reverted."
  - "_lym/landing/summary.md ## Design decisions and ## Tests: settle whether the description now says the board pusher's wait on the board write lock is bounded. It must no longer say that the write lock stays as it is. Also settle whether the description lists the new test step."
---

The arbiter ruled to bound the board write lock for the board pusher and to accept the waits in `pauserecord.Admit` and the push-round lock.
Round 3 should check that the code now matches that ruling.
