## Goal

```markdown
**Seen (2026-12-15):** account A stood at 87 % of its seven-day window with about 21 h to its reset. Past `claude.pacing.orch_reserve` (85), every task session went to account B, which reached 94 %, while A sat with only the orch on it. The operator called 85 % conservative that close to the reset.

**Idea:** size the reserve as the room the hub's orchs are forecast to need until the reset, from their measured rates, in place of a fixed percentage: the reserve shrinks as the reset nears, and a task session may take an orch account up to its limit less that room. The key stays as a floor or a cap, not the sole rule.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity LOW, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-af8b85 -->
- Ruled by arbiter on 2026-12-15, on finding F4, at round 1 at Code-Bouncer of run orch-reserve-by-time-left: Keep the count of every orch on the account, all hubs included. They all draw on the same seven-day window, and the limit stays max(orch_reserve, 100 - need), so it never falls under the key. This needs no fix.
<!-- /lym:ruling arbiter-r1-af8b85 -->

<!-- lym:ruling parent-a6a4ed -->
- Ruled by parent on 2026-12-15, on finding F4: Accept the machine-wide count: every orch session on the account draws on the same seven-day window, whichever hub it serves, so counting them all is the right reserve, and it only enlarges the reserve within the key's bound.
<!-- /lym:ruling parent-a6a4ed -->

<!-- lym:ruling arbiter-r2-1a9744 -->
- Ruled by arbiter on 2026-12-15, on finding F1, at round 2 at Code-Bouncer of run orch-reserve-by-time-left: Keep the count of every orch on the account, all hubs included. They all draw on the same seven-day window, and the limit stays max(orch_reserve, 100 - need), so it never falls under the key. No fix is needed.
<!-- /lym:ruling arbiter-r2-1a9744 -->
