# Board pusher pushes owed commits at once; a board push clears its age

## What was wrong

The board's background pusher (`lym loom pusher --board`) took its pusher lock, marked the board owed in the push ledger and then never pushed.
The cause was in `internal/runpusher/run.go`:
`awaitDue` read the clock once as `now`, then `nextDue` read it again and returned that second reading as the due time of an attempt due at once.
The board's and the landing target's attempts are always due at once, so `now.Before(due)` held on every pass:
the pusher waited a few hundred nanoseconds, read both clocks again and found the attempt a moment in the future again, without end.
No attempt was ever recorded, which matches a ledger holding only `first_owed`.
A records target took the same path once its milestone or max age had come.

`lym board sync` pushed the board, but nothing cleared the board's ledger entry,
so the status bar's sync age kept counting from when the stuck pusher first marked the board owed.

## The change

- `nextDue` takes the caller's `now` and never reads the clock itself, so an attempt due at once is due at the instant `awaitDue` compares it with.
  `TestRun` gains a row whose fake clock moves at every read, as a real clock does;
  on the old code the board pusher waits on and pushes nothing, and with the fix it pushes once with no wait.
- The board pusher's wait for the board's push lock is bounded.
  `Bolt.Sync` and `coalescePush` take a lock wait, with `fabriclayout.LockWaitUnbounded` keeping the old blocking wait.
  `Board.PusherSync` waits `fabriclayout.StatusPushLockWait`, or `Config.PushLockWait` when set, so a stuck holder of `board.push.lock` cannot hold it off for good.
  A lock still held after the wait is an owed failure wrapping `fabricengine.ErrPushLockBusy`, which the pusher retries on its interval.
  `Sync`, behind `lym board sync`, still waits for the lock without bound.
- A board push by any path ends the board's owed push.
  `boardengine.Sync` and `pushOwnerCommit`, which carries the pushed status, ahead-of, owner and claim writes, call `settleOwedPush`.
  Once the board has no uncommitted change and no commit origin lacks, it removes the board's entry from the hub's push ledger.
  The removal sets the ledger's clear time, so the sync age starts again from the push.
  A pushed write whose ledger update fails only logs it, since its commit is already on origin.

## Design decisions

- The fix moves the clock read rather than adding a tolerance to the comparison, so the due time comes from one reading and no gap is too small to matter.
- The other waits named as possible causes stay as they are.
  The pause gate's `Admit` only waits while a pause covers the hub, and the board pusher already stops before its push when one does.
  The push-round lock's holder runs one bounded `git push`.
  The board write lock is held only for the length of one board write.
- The removal checks that the board is level before it removes the entry, so a write that lands between the push and the check keeps the board owed for its pusher.
- A running board pusher that finds its entry gone recreates it only while the board is ahead, and removes it again on its next level pass.

## Tests

- `internal/runpusher` `TestRun`: row `TheBoardPushesAtOnceWhileTheClockMovesBetweenReads`.
- `internal/boardengine` `TestSync_Scenario`: steps `LevelBoardClearsItsOwedLedgerEntry` and `PusherSyncLeavesThePushOwedWhileThePushLockStaysHeld`.

## Merge danger

**Door:** two-way
**Blast radius:** pusher
