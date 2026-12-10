# Make the board pusher push at once and clear its owed age on any push

The board's background pusher (`lym loom pusher --board`) held `.lym/pusher/board.lock`, slept, and never pushed.
Its push ledger entry held only `first_owed` and no attempt.
`lym board sync` pushed the board, but left that entry standing,
so the hub's sync age kept counting from when the stuck pusher started.

## The change

- **The pusher no longer waits past a due attempt.**
  `nextDue` in `internal/runpusher/run.go` read the clock a second time for an attempt due at once,
  as the board's always is.
  `awaitDue` then found the due time a moment past its own read, waited on it, and repeated without end.
  `nextDue` now takes the `now` its caller compares against, so an attempt due at once is due at that read.
- **The board pusher's waits for the push lock and the board write lock are bounded.**
  `Board.PusherSync` waits for the board's push lock and the board write lock for at most `Config.PushLockWait`,
  defaulting to `fabriclayout.StatusPushLockWait`.
  A lock still held after the wait returns an error wrapping `fabricengine.ErrPushLockBusy`,
  which the pusher reads as an owed push and retries on its interval.
  `Bolt.Sync` and `coalescePush` take the wait as a new parameter; `Sync` passes `fabriclayout.LockWaitUnbounded` and keeps blocking.
- **Every push of the board's checkout settles its owed entry.**
  The new `boardengine.SettleOwedPush` removes the board's entry from the hub's push ledger once the checkout has no uncommitted change and no unpushed commit.
  It runs after `Sync`, the pushed owner write, the hub-wide config commit and reconcile, the shortname record and the config heal.

## Design decisions

- `settleOwedPush` reads the ledger entry before its level check and removes it only while `FirstOwed` and `LastAttempt` still match.
  An entry a pusher rewrote for a commit made after the check stands.
- A failure to settle is logged and not returned, since the push already landed and the cost is a stale sync age.
- Only the background pusher's waits are bounded; `lym board sync` keeps waiting for the locks as long as another push holds them.
- `coalescePush` now takes the push lock through `acquirePushLock`, which also calls `signalLockWait` before waiting, for every bolt sync.

## Tests

- `TestRun/TheBoardPushesAtOnceWhileTheClockMovesBetweenReads` advances the fake clock at each read; before the fix it waits and pushes nothing.
- `TestSync_Scenario` gains steps asserting that `PusherSync` returns an owed `ErrPushLockBusy` failure with nothing pushed while the push lock,
  or the board write lock, stays held.
- `stepSyncDirtyBoardCommitsAndPushes` seeds a stale ledger entry and asserts `Sync` removes it.

## To check by hand

- The change bounds two of the four waits on the board pusher's path and leaves two unbounded:
  `pauserecord.Admit` in `coalescePush`, and the per-repository push-round lock `lym-push-round.lock`.
  So the pusher can still park on either of them.
  `Admit` waits only while an operator pause covers the process, and the push-round lock's holder runs one `git push` under `gitexec`'s timeout and stall bound.
  Decide whether that is acceptable, or whether these two should also become an owed push the pusher retries.
- The `nextDue` fix is in the shared pusher loop, so it changes when every target's attempt falls due:
  the landing target's and records targets' as well as the board's.
  Watch a run's pushers after deploy too.
- Deploy and confirm on a live hub that a board pusher with commits owed pushes within its interval,
  and that the status bar's sync age drops once `lym board sync` pushes.

## Merge danger

**Door:** two-way
**Blast radius:** pushers
