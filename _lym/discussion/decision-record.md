## Goal

```markdown
## What was seen (2026-12-07)

Research task `area-outside-needs-survey` ran its darn writer on Fable.
Most of its work drove real hubs through tier3 tests: it built a walk harness, ran shakedown calls and two walks, over two hours.
Fable is too costly and slow for driving tests.

## Operator decision (2026-12-07)

Ship a new profile, `driver`, for work that runs things: trials, walks and test drives against a real hub.
It is the `research` profile with a Sonnet writer, as `docs` already has: `report_dir` `docs/research`, drift off,
the same review bounds, and `darn.writer` `sonnet[medium]`.
A driver run writes its own report of what it ran and recorded.
Any analysis afterwards is an ordinary darn task with the `research` profile and its default writer.

## Work

- Ship the profile `driver` in lym's shipped profiles, beside `research`.
- `lym board profiles`, the profile docs and the board policy's profile list name `driver` and what it is for.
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
  - bench-pair-guard-widened-for-driver (class decision, severity MEDIUM, open in rounds 1)
  - board-policy-trial-rule-research-only (class consistency, severity MEDIUM, open in rounds 1)
  - overview-profile-list-omits-driver (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-173c63 -->
- Ruled by parent on 2026-12-07, on finding F1: Keep: the role-guard widening is in scope. The operator decision (2026-12-07) makes driver the research profile with a Sonnet writer, so a driver run keeps every right a research run has, bench pairs included; F4 and F5 apply.
<!-- /lym:ruling parent-173c63 -->

<!-- lym:ruling arbiter-r1-17755c -->
- Ruled by arbiter on 2026-12-07, on finding F1, at round 1 at Code-Bouncer of run trial-profile-sonnet-driver: Keep the bench-pair guard widening for driver runs; the operator decision makes driver the research profile with a Sonnet writer for trials on a real hub, so it gets research's bench-pair admission, and F4 and F5 apply as fixed.
<!-- /lym:ruling arbiter-r1-17755c -->
