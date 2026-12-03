# A run claim stands committed when a held board lock defers its push

A run's start writes a claim on its board entry: a pull-first commit of the Bolt, then a push it waits for.
When another write on the same machine held the board write lock through the push and its one retry,
the claim came back as `ErrClaimPushRefused`,
and the start blocked at `Worktree-Create` although the claim commit was already made.
Two runs released together hit this, one on the other's start.

## What changes

- `pushOwnerCommit` in `internal/boardengine/ownerset.go`: a claim whose second push a held lock still defers now returns nil.
  It logs the deferral and starts the board's background pusher, which carries the commit;
  the push the lock deferred is already recorded as owed, so a failed spawn still leaves it to the board's next push.
- A claim push that origin rejects over a moved ref still returns `ErrClaimPushRefused`, and so still takes the `board-claim` transient class.
- An owner write that is not a claim keeps its refusal naming `lym board sync`:
  ownership decides which machine runs an entry, so it is never left unconfirmed.
- The doc comments of `ErrClaimPushRefused`, `SetOwners`, `pushOwnerCommit` and `shedengine.TransientBoardClaim`,
  and the concurrency section of the `boardengine` package doc, now describe the narrower refusal.

## Design decisions

- The claim goes on rather than waiting for the lock: the lock holder's own push carries the claim commit,
  and a wait inside the row would only stretch the start beside a long write.
- The claim records a run status, never an owner, and the start checks the owner after a pull before it claims,
  so a claim not yet on origin moves no run between machines.
  Should another machine's write on that entry reach origin first, its replay keeps origin's write, as for any board write.

## Tests

`TestSetOwners/DeferredPush_ClaimPushStillAheadIsKeptForTheBoardPusher` in `internal/boardengine/ownerset_integration_test.go` replaces the row that pinned the refusal.
With the lock held through both pushes, it asserts that the claim returns no error, records the entry,
and stands in the local board's head while origin holds no status for it yet.
On the code before this change the row fails, since the claim returned `ErrClaimPushRefused`.

## Merge danger

**Door:** two-way
**Blast radius:** board
