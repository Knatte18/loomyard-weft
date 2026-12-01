## Goal

```markdown
## Seen (2026-12-01)

`fabric-engine-tests-collapse` deleted only the engine tests whose rule a `fabriccore` row already covers:
29 of 499 top-level tests, far short of one real-repository test per action kind and one per flow shape.
The rest assert rules that have no `fabriccore` row, so deleting them would lose coverage.

## Idea

Move the rules that still live only in `internal/fabricengine` into `internal/fabriccore` as table rows,
then delete the engine scenario tests those rows now cover,
down to about one real-repository test per action kind and one per flow shape.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 2)
  - goal-not-reached-rules-remain-in-engine (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
