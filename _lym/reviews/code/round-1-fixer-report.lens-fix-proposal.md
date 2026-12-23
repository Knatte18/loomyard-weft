```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's own proposals that the fix carried out.

**1. MEDIUM: comment on `hostedHolderReleaseWait` (`internal/runpusher/inprocess.go:20`, F2)**
The comment "The longest steps a cancel leaves running are a one-minute nap in a host wait and then two half-minute lock waits." does not hold.
- The same change's `doc.go` says the cancel ends "no wait on the driver of a pair being removed".
- The pusher's `HandOver` goes through `pairteardown.HandOverOwnedElsewhere` (`internal/loomcli/pusher.go`). Pair teardown bounds its driver waits by `runLockWait = 2 * time.Minute` (`internal/pairteardown/loop.go:21`), far longer than a half-minute lock wait. I did not trace whether this hand-over path reaches that wait.
- "and then" also says the three steps run in sequence. That adds up to exactly the two-minute bound, so the constant would not cover them. The review's wording claimed no sequence between the nap and the lock waits.

A fix is to drop the "longest" claim, or name the steps the two minutes is meant to cover without ordering the nap before the lock waits.

**2. MEDIUM: new bullet in `_lym/landing/summary.md` under `## Design decisions` (F3)**
"The sites are `pushledger.Update`, `MarkMilestone` and `List`, the helpers in `internal/state/state.go`, and the Bolt's `acquireWriteLock`" reads as the complete list, and it is not.
- `acquireBoardWriteLock` in `internal/boardengine/sync.go:178-184` calls `flock.AcquireWriteLock` with no context when the wait is `LockWaitUnbounded`. It is a separate site for the board's write lock.
- `internal/boardengine/board.go:191` takes a lock the same way.
- The records write lock is also taken unbounded and without a context, through `acquireWeftWriteLock` (`internal/fabricengine/merge.go:26`) and direct calls such as `recordsgit.go:159`. I did not check which of these the pusher reaches.

A fix is to say "Sites include …" and add `acquireBoardWriteLock`.

No other breakage found in the proposals for F1 and F4–F9.

Tool calls:
1. grep for `lock.Acquire*` sites and hand-over waits: the context held no inventory of lock sites.
2. `awk` and grep over `boardengine/sync.go`, the records lock sites and `loomcli/pusher.go`: none of these spans was in context.
