# Board and weft write locks no longer wait on a fetch or a push

A board write, such as `lym loom decision add` storing a run's record on its board entry,
takes the board write lock (`board.lock`).
A records commit takes the weft write lock.
Several fabric paths held one of these locks while they waited on a push lock, fetched or pushed,
so local writes could queue behind other processes' network work.
At load 16 to 25 on 12 cores, one `decision add` took 43 to 44 seconds and another hung past a minute.
The lock waits are the cause inferred from reading the code; neither run was timed step by step.

The write locks on these paths now cover local work alone.

## What changed

The changes are in `internal/fabricengine`, with the merge flow's rule in `internal/fabriccore`.

- **Bolt pulls** (`Bolt.Pull`, `Bolt.PullThenCommitWritten`) took the board write lock first,
  and under it waited on the board checkout's push lock and then fetched.
  They now fetch holding no lock (`fetchForPull`) and then take both locks for the local replay (`pullLocked`).
  `PullThenCommitWritten` releases the push lock after the replay and keeps the board write lock across its writes.
- **The board's rejected-push retry** (`retryBoltPush`) held the board write lock across the wait on the push lock,
  the fetch and the second push.
  It now fetches, takes the push lock, try-acquires the board write lock for the replay alone,
  and releases it before it pushes.
- **Weft replays during a pull** (`lockWeftForReplay`) took the weft write lock and then waited on the push lock.
  They now take the two as board pulls do.
- **The weft's rejected-push retry** (`retryWeftPush`) now releases the weft write lock before it pushes.
- **A merge into its target** fetched the code side under the weft write lock.
  The merge flow now asks for the fetch before the lock (`FieldMergeFetch`),
  and only classes and fast-forwards the checkout under it.

The board's retry also behaves differently when another process holds the board write lock.
It used to defer at once, without touching the push lock.
It now fetches, then waits without bound for the push lock, and only then tries the write lock and defers.
So that push can block behind another push, and a failed fetch is returned instead of a deferral.

## Design decisions

- A pull or a weft replay has no fixed order between its push lock and its write lock (`acquirePushAndWriteLocks`).
  It waits on one and only tries the other;
  on a miss it releases the first and waits on the one it found held.
  A process built before this change takes the write lock and then waits on the push lock,
  so a fixed push-then-write order could deadlock against it.
  The waits block on the lock itself, with no polling.
- A pull still replays under the push lock, because a coalesced push rebases the board under that lock alone.
- A fetch writes only refs and objects, so a board write can run beside it.
- The pause gate still comes before the first network call, so a paused pull or retry holds neither lock.

## To check by hand

- **Lock order against processes built before this change**
  (`pullLocked` in `internal/fabricengine/bolt.go`, `lockWeftForReplay` in `internal/fabricengine/pull.go`).
  Such a process waits on the push lock without bound while it holds the write lock,
  and long-lived ones keep their old binary after a rebuild.
  A new pull that held the push lock and waited on the write lock would deadlock with it.
  `acquirePushAndWriteLocks` never waits while holding either lock;
  no test runs an old binary against a new one.
- **One older deadlock remains across builds.**
  `recordHeldLanding` (`internal/loomcli/landingdeps.go`) holds the pair's push lock while its status commit waits on
  the weft write lock.
  A weft replay in a process built before this change takes the two in the opposite order and can still deadlock with it,
  as it could before.
- **Duration of `lym loom decision add` under load.**
  The aim is a return in about a second.
  No before and after timing of its steps under CPU load comes with this change,
  so time it on a busy hub.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
