## Goal

```markdown
## Seen (2026-12-01)

The orchestrator survey of October 2026 (yylo) chooses review depth and gate scope from globs over the changed paths:
a change to sensitive paths gets the deeper review and the wider gate, a change elsewhere the lighter ones.
lym sets a run's review rounds from its board profile, chosen before the run, and its gate scope from the gate key alone.

## Idea

A hub config maps path globs to a risk level.
The paths a run changed pick its review profile and its gate scope before Finalize:
a change confined to low-risk paths takes the lighter review and the changed packages alone,
and one touching a high-risk path takes the deeper review and the packages that depend on it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F16 (class consistency, severity BLOCKING, open in rounds 2)
  - F17 (class consistency, severity BLOCKING, open in rounds 2)
  - F18 (class design, severity BLOCKING, open in rounds 2)
  - F20 (class decision, severity MEDIUM, open in rounds 2)
  - low-risk-leaves-gate-scope (class design, severity MEDIUM, open in rounds 1, 2)
  - profile-budget-only-two-keys (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
