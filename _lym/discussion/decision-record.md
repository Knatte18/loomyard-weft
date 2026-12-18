## Goal

```markdown
## Seen

Run peer-service-pairing, 2026-12-18, Plan-Bouncer round 4 at hard cap 4 (cause budget).
The run held an extra-round grant at `_lym/reviews/plan/hard-cap-grant.yaml` (round 4, with the escalation's hash),
yet `lym loom circling continue peer-service-pairing` refused at the hard cap and named raising `plan.hard_max_bounces` instead.
The orch had to accept the round unconverged.

## Idea

`circling continue` honours a grant recorded for the escalated round and runs the one extra round it grants,
or the verb that writes the grant is removed, so no run is told an extra round exists when none can run.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - cap-prose-omits-carried-grant (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
