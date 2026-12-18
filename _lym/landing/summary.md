# Push a deferred board write through a board sync instead of refusing it

A burst of board writes can hold the board lock while another write's push is due.
That push is deferred and the board stays ahead of origin.
Until now a non-claim owner write refused with `ErrPushDeferred` after one retry,
and the dobby's catch-up and start of a task then refused until someone ran `lym board sync` by hand.

The catch-up code (`internal/battencli/catchup.go`, `internal/dobbyengine`) is unchanged; only a comment in `internal/dobbyengine/geometry.go` is.
The fix lives in the write that held the lock, which now pushes its own pending commit.
The catch-up so meets a board that is no longer ahead, except after a refusal that survives all attempts.

A deferred push is the board's own pending work, not a conflict.
A board write whose push a held lock defers now pushes again through a board sync, as `lym board sync` does.
It refuses only when the push is still deferred after the last attempt.

## What changes

- `internal/boardengine/ownerset.go`: `pushOwnerCommit` makes up to `ownerPushAttempts` (20) pushes of a non-claim write, one `ownerPushRetryWait` apart.
  The first two push the Bolt's commits as before.
  A later one goes through the new `pushOwnerAttempt`, which runs a board sync that waits a bounded time for its locks.
  That sync commits what other writers left uncommitted, then pushes.
  A sync whose locks stay held counts as a push that is still deferred, so the next attempt follows.
- `internal/boardengine/ownerplan.go`: `afterOwnerPush` retries a non-claim write still ahead until the last attempt, and only then returns the error wrapping `ErrPushDeferred`.
- A claim keeps its behavior: a claim still deferred after its retry stays committed, and the write starts the board's pusher.
- `ErrPushDeferred` and `PassExitBoardPushDeferred` now read "past every retry".
  The doc comment of `PassExitBoardPushDeferred` states that the dobby answers a first pass exiting with that code with a board sync and one more start of the task.
  That answer is existing behavior this change does not touch, and no code for it is in the diff.
- Tests: `afterOwnerPush` is covered for a retry before the last attempt and the refusal at it.
  `SetOwners` is covered for a push that lands on the second wait, one that lands after a sync whose lock stays held for a wait, and a claim.

## Decisions

- The refusal stays bounded rather than waiting without limit, so a lock that never frees cannot hang a write.
  The ideal is a refusal only when the push fails, but a write whose push stays deferred through every attempt still returns `ErrPushDeferred`.
  Per the doc comment of `PassExitBoardPushDeferred`, the dobby answers that with a board sync and a new start.
- The stacked worst-case wait of the `ahead_of` write (`writeThroughDeferredPush` in `internal/loomcli/aheadwiring.go`) is accepted as it stands, and that file is unchanged.

## To check by hand

- The choice of 20 attempts at one second each as the bound: it is a judgment about how long a burst of board writes holds the lock, not a measured figure.
- That the bounded refusal still leaves the dobby's catch-up scheduling: it relies on the dobby's board sync and new start, implemented outside this diff, rather than on the write never refusing.
- The worst-case wait of `writeThroughDeferredPush` in `internal/loomcli/aheadwiring.go`, where its own waits stack with the attempts above.

## Merge danger

**Door:** two-way
**Blast radius:** boardengine
