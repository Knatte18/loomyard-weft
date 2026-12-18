## Goal

```markdown
## Seen

On 2026-12-18 a burst of board writes, `lym board set-deps` over many tasks while the dobby and triage also wrote, held the board lock while a write's push was due.
The push was deferred, and the board stayed ahead of origin.
Twice that afternoon the next step then refused:
the dobby's start of a task (`batten run: the catch-up failed`) and later the dobby's whole catch-up from origin,
both with "a held board lock deferred the push of the commit, and the board is still ahead of origin: run `lym board sync`".
The dobby scheduled nothing until the orch ran `lym board sync` by hand.

## Idea

A deferred push is the board's own pending work, not a conflict.
The catch-up, and the write that held the lock once it releases it, push the pending board commit themselves,
the way `lym board sync` does, and refuse only when that push fails.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - F3 (class decision, severity LOW, open in rounds 1)
  - bounded-refusal-departs-from-goal (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-fdaae7 -->
- Ruled by arbiter on 2026-12-18, on finding F1, at round 1 at Code-Bouncer of run dobby-catchup-board-ahead: Keep the bounded refusal at ownerPushAttempts: after 20 attempts a still-deferred non-claim write returns ErrPushDeferred, which dobby answers with a board sync and a new start, so no hand-run sync is needed.
<!-- /lym:ruling arbiter-r1-fdaae7 -->

<!-- lym:ruling arbiter-r1-dfd1b5 -->
- Ruled by arbiter on 2026-12-18, on finding F3, at round 1 at Code-Bouncer of run dobby-catchup-board-ahead: Accept the stacked worst-case wait of the ahead_of write as it stands; writeThroughDeferredPush in internal/loomcli/aheadwiring.go stays unchanged.
<!-- /lym:ruling arbiter-r1-dfd1b5 -->
