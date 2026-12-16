## Goal

```markdown
## Seen

The lyt sandbox trial `area-trial-lyt` stopped at its red step 3, by its plan's stop rule.
Its steps 4 to 7 are recorded as not run in `docs/research/area-trial-lyt.md`.

## Idea

Once a tented agent's local gate tier runs, run steps 4 to 7 of that trial's plan as a second trial on the lyt sandbox hub,
under the same caps and rules as the first, and record each step's result in a report of its own.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - precondition-tented-local-tier-unrecorded (class consistency, severity MEDIUM, open in rounds 1)
  - step6-green-on-relayed-exchange (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
