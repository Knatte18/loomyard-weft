## Goal

```markdown
## Seen (operator, 2026-12-13)

After every wake of the machine in recent days, every reed window showed `sync: <n>m` climbing for days (2488m on the loomyard hub).

The board pusher of the loomyard hub, `lym loom pusher --worktree <hub>/_bolt --board --round-window`, started on 2026-12-10, was still alive.
It slept in a futex wait, held `.lym/pusher/board.lock`, and had no git child.
The ledger entry `.lym/push-ledger/board.json` held only `first_owed` from 2026-12-11 19:10 and no `last_attempt`, so that pusher had made no attempt for about 41 hours.
Each new pusher a board write started logged `runpusher: the pusher exits, leaving the push to the pusher holding the lock` and exited.
Nothing pushed but the odd direct board sync, and the Bolt checkout stood 41 commits ahead of origin.
The tenter hub's board pusher, started 2026-12-09, was in the same state, and so were pushers of other hubs started before the sleep.
Killing the hung pusher let the next one take the lock; the board reached origin within seconds and the ledger entry went.

## Aim

Find why a pusher stops attempting across a suspend while it keeps its lock, and fix it, so a wake never leaves a target unpushed.
Candidates to check in the code:

- a wait on a timer or context that never fires after suspend (Go timers run on the monotonic clock, which stops during suspend);
- a git or network call hung on a connection the suspend killed;
- a lost wake signal.

Whatever the cause, a newcomer must not defer forever to a lock holder that makes no progress.
Add a liveness check, such as the holder's last attempt in the ledger against its interval,
so a newcomer takes over from a holder that has made no attempt in several intervals.

A test reproduces the stuck holder with a fake clock or a blocked push and shows a newcomer taking over.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - landing-holder-exempt-from-liveness (class scope, severity MEDIUM, open in rounds 1)
  - missing-holder-record-silent-noop-takeover (class design, severity MEDIUM, open in rounds 1)
  - no-test-takes-over-real-lock (class scope, severity MEDIUM, open in rounds 1)
  - racing-newcomers-end-fresh-holder (class design, severity MEDIUM, open in rounds 1)
  - stall-cause-not-found-or-fixed (class scope, severity BLOCKING, open in rounds 1)
  - unendable-holder-spawns-without-backoff (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
