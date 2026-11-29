# Board and weft write locks no longer wait on a fetch or a push

A board write, such as storing a run's decision record on its entry, takes the board write lock (`board.lock`).
A records commit takes the weft write lock.
Several fabric paths held one of these locks while they waited on a push lock or ran a fetch.
Under load, every local write then queued behind other processes' network work:
one `lym loom decision add` took over 40 seconds, and another hung past a minute.

## What changed

All changes are in `internal/fabricengine`.

- **Bolt pulls** (`Bolt.Pull`, `Bolt.PullThenCommitWritten`) used to take the board write lock first.
  Under it they waited on the board checkout's push lock (`lym-push.lock`) and then fetched.
  They now fetch holding no lock (`fetchForPull`), take the push lock, and take the board write lock only after that, for the local replay (`pullLocked`).
  `PullThenCommitWritten` keeps the board write lock across its writes and releases the push lock once the replay is done.
  A fetch writes only refs and objects, so a board write can run beside it.
- **The board's rejected-push retry** (`retryBoltPush`) used to try-acquire the board write lock and hold it across the fetch, the wait on the push lock and the second push.
  It now fetches first and takes the push lock.
  It then try-acquires the board write lock for the replay alone (`replayBoltOntoUpstream`) and releases it before it pushes.
- **Weft replays during a pull** (`lockWeftForReplay`) took the weft write lock and then waited on `fabric.push.lock`.
  They now take the push lock first and then the write lock.
  That is the order `HoldPairPushLock`'s caller already used when it committed status records under a held push lock,
  so the two paths can no longer each hold one lock and wait on the other.
- **The weft's rejected-push retry** (`retryWeftPush`) held the weft write lock across `PushRebaseFree`.
  Its replay moved into `replayWeftOntoUpstream`, and the write lock is released before the push.

The package doc states the rule in one place:
a pull or a rejected push's replay fetches holding no write lock, takes its push lock, and only then its write lock,
and it releases the write lock before any push.

## Design decisions

- The lock order is now push lock, then write lock, for the board and for the weft.
  `tryRecordsLocks` keeps its write-then-push order, because it only try-acquires and holds nothing between tries, so it cannot deadlock against either order.
- The pause gate still comes before the first network call.
  A pull or retry is admitted before it fetches, so the fetch passes the gate and a pause still holds the call with both locks free.
- The pause-gate tests already in place keep pinning that both locks are free whenever a pause holds a pull or a retry.
- No timings were taken under load, because the load that showed the delay cannot be reproduced on demand.
  So this description makes no claim about how long the verb takes after the change.
- Two smaller costs the report found are left as they are:
  the `git show` per past record version in `checkDarnRecord`,
  and the one-second backoff in `notifyLiveRuns` when the creel daemon has to start.
  Neither waits on a lock held across network work.

## Tests

The row of `TestBolt_PullThenCommitWritten` that holds the push lock no longer sleeps for a fixed 300 ms.
It holds the push lock and starts the pull.
Then it waits until the board's tracking ref reaches the moved upstream, which proves the fetch ran before the wait on the lock.
At that point it asserts that the board write lock is free and that HEAD has not moved.
On the old code the fetch ran only after the push lock was taken, so the tracking ref never moves while the test holds the lock, and the row fails.
The weft ordering has no signal that would show deterministically when a pull is waiting on the push lock.
It rests on the existing pull, replay and pause-gate tests.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
