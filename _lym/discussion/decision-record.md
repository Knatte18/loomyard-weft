## Goal

```markdown
## What was seen (2026-12-10)

On OSL-1046, after deploying main `c096833ec` (which carries `e49384891` push per hub and `549548d92` milestones and per-host backoff),
the board pusher of three hubs, `lym loom pusher --worktree <hub>/_bolt --board`, one with `--round-window`,
started right after the deploy, holds `_bolt/.lym/pusher/board.lock`, sleeps in futex with no git child, and never pushes.
`_bolt` stood 2 to 31 commits ahead of origin for over 30 minutes.
`_bolt/.lym/push-ledger/board.json` held only `first_owed`, set when the pusher started, and no attempt record.
No per-host backoff records existed.

On this machine the loomyard hub's board pusher, started 2026-12-09, showed the same:
a ledger with only `first_owed` 09:13 and no attempt for over four hours, its threads in futex and one in a sleep,
holding only `.lym/pusher/board.lock`, with no pause waiters.
The prime's status bar read `sync: 270m`.
`lym board sync` pushed the board at once, but left the ledger's `first_owed` standing, so the status bar kept its age.

## Where the code points

A read of the code (not confirmed on a live process):
the board's `nextDue` (`internal/runpusher/run.go`) returns `due = now`, so the pusher never waits on a timer, milestone or max age;
with `first_owed` written and no attempt recorded, it is parked inside `attemptPush` → `deps.Push`,
which for the board is `Board.PusherSync` (`internal/loomcli/pusher.go`) → `boardengine` sync → `fabricengine` `coalescePush`.
Candidates: the pause gate's `pauserecord.Admit`, which the board pusher is not exempt from;
a blocking flock on `board.push.lock` or the board write lock;
or the per-repository push-round lock `lym-push-round.lock` added by `e49384891`.

## The fix

- Find where the board pusher parks, reproduce it in a test, and fix it so a board pusher pushes owed commits at once,
  and never waits unbounded on a lock or gate: a bounded wait reports the push as still owed and retries.
- A push of the board by any path, `lym board sync` included, clears the board's owed record in the push ledger,
  so the status bar's sync age shows what is unpushed, not when a stuck pusher started.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - board-pusher-other-waits-unbounded (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-97a875 -->
- Ruled by arbiter on 2026-12-10, on finding F1, at round 1 at Code-Bouncer of run board-pusher-never-pushes: Bound the board write lock for the board pusher: in internal/boardengine/sync.go pass syncBoard's lockWait into commitDirty and, when it is not fabriclayout.LockWaitUnbounded, take the lock with lock.AcquireWriteLockWithin(lockPath, lockWait), returning on a timeout an error wrapping fabricengine.ErrPushLockBusy so the pusher reads it as owed and retries; Sync keeps its unbounded wait; add a test that PusherSync with the write lock held returns an owed error within its wait. Accept the gap for pauserecord.Admit and the gitrepo push-round lock, which stay as they are: Admit waits only while the operator's pause covers the process, which attemptPush checks first, and the push-round lock's holder runs one git push under gitexec's timeout and stall bound.
<!-- /lym:ruling arbiter-r1-97a875 -->

<!-- lym:ruling parent-9c98b8 -->
- Ruled by parent on 2026-12-10, on finding F1: Option (b): bound every remaining wait (commitDirty write lock, pauserecord.Admit, push-round lock) as an owed push the pusher retries, building a bounded variant where none exists
<!-- /lym:ruling parent-9c98b8 -->
