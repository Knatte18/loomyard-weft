## Goal

```markdown
## Seen

The raddle filing line in `internal/loomshed/raddlefile.go` always says "every filed task is released, bar one under a park",
whether or not any filed task stands under a park.
For autonomy-full-module (2026-12-17) none of the five filed tasks was parked, and the orch relayed the clause to the operator as a fact once before.

## Idea

Name the parked tasks in the line, and leave the clause out when none is parked.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - battencli-nil-seam-table-misses-parked (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
