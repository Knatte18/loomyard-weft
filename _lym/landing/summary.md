# Push a deferred Bolt write through a sync before refusing it

A `boardengine` write that waits for its own push refused after one retry when a held write lock kept deferring that push.
These writes are the owner write, a run's status write and the machine registration a catch-up makes.
The commit stayed local and the write returned `ErrPushDeferred`, asking for `lym board sync` by hand.
In `dobbyengine` that refusal stopped a task's start and, later, the whole catch-up from origin:
nothing was scheduled until someone ran the sync.

A deferred push is pending work of the Bolt checkout itself, not a conflict, so the write now pushes it.
After its first retry, a write other than a claim keeps going with a sync of its own, one second apart.
Each sync commits what other writers left uncommitted and pushes the checkout, as `lym board sync` does.
The write refuses with `ErrPushDeferred` only when the checkout is still ahead of origin after the last attempt,
and any other push failure is returned as before.

## Design decisions

- The fix sits in `pushOwnerCommit`, which every waiting write shares, so the catch-up's registration and a run's status write both gain it.
  The `dobbyengine` handling of a deferred-push exit stays, as the answer to a refusal that still outlasts the bound.
- Attempts after the first retry run `syncBoard` with a one-second lock wait.
  A sync whose locks stay held counts as still ahead, not as a failure, so a burst of other writes is waited out.
- The bound is `ownerPushAttempts`, twenty pushes, so a write never waits without end on a lock another process keeps.
- A claim keeps its behaviour: after its retry it stands committed and leaves the push to the background pusher.
- The other half of the idea, that the write holding the lock pushes once it releases it, needs no change:
  those writes start the background pusher, which pushes every local commit, the deferred one included.

## Merge danger

**Door:** two-way
**Blast radius:** boardengine
