## Goal

```markdown
## Seen (2026-12-01)

From 18:58 UTC no landing on the prime's `main` reached origin by itself:
`project-chain-settings` (0e4f21e36) and `plan-review-loop` (6bcf86f08) each stalled at batten's Land row,
whose deploy refused with "HEAD <sha> is not on origin/main".
The orch pushed `main` by hand each time and reran `lym batten run <slug>`, which landed them.

## Cause

A stale landing in the push ledger blocked every later push of `main` (times local, +0100):

1. `circling-decision-routes` reached `main` in a chain with `fabric-rules-into-core`.
   The `--landing` pusher pushed bb8030c37 at 19:52:04 and marked the entry done at 19:52:13.
2. A board sync at 19:53:20 pruned the `circling-decision-routes` entry.
3. That run's own Finalize, after 12 minutes waiting for the parent lock behind `farm-provisioning`, ran `LandLocally` at 19:58:39
   and recorded a landing with tip bb8030c37 again in `_bolt/.lym/push-ledger/landing.json`.
4. Origin already held bb8030c37, so `settleOnOrigin` calls `DoneWrite` on it (`internal/runpusher/parent.go`, about :290).
   `DoneWrite` (`internal/runpusher/parentseams.go`, about :216) ends in `Store.SetStatus`,
   which returns `task not found` for the pruned entry (`internal/boardengine/store.go`, about :817).
5. That error is read as owed (`parent.go` about :304, :433, :636), and `internal/runpusher/run.go` about :455 returns before `PushTip` runs.
   The retry is quiet, so no log names it, and every later landing waited behind it.

The orch removed the stale `landing.json` by hand on 2026-12-01 to unblock `main`.

## Fix

- A `DoneWrite` for a run whose board entry is gone succeeds: a pruned entry is already settled.
- One landing's failed `DoneWrite` no longer stops `settleParent` from pushing the parent's tip.
- A Finalize that lands a tip origin already holds, for a run already marked done, records no new landing.
- An owed retry that fails the same way repeatedly is logged with its cause, so a stuck ledger shows up.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity BLOCKING, open in rounds 2)
  - F7 (class design, severity BLOCKING, open in rounds 2)
  - done-write-stand-in-forbidden (class decision, severity BLOCKING, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
