# Board pusher holds its lock and never pushes; board sync leaves the owed age standing

`board-pusher-never-pushes` · Task · bug, loom, board, fabric · running · Code-Burler-Review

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
