## Goal

```markdown
## What was seen (2026-12-07)

Under `beam.autonomy: full`, `ApplyAutonomy` forces `loom.raddle.auto_approve` on,
so a raddle run files its proposal as soon as the proposal's gate passes, with no one reviewing the split.

## Operator decision (2026-12-07)

Raddle is to be tuned until its splits are right; it gets no second seat.
Until it is trusted, the raddle agent posts its proposal to its parent and files it only after the parent approves.

## Work

- Under autonomy, a raddle proposal goes to the run's parent for approval instead of approving itself:
  the parent answers approve or names what to change, and `lym loom raddle-approve` runs on that approval.
- The operator's own approval keeps working as today when autonomy is off.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - autonomy-answerer-can-approve-raddle-split (class design, severity MEDIUM, open in rounds 1)
  - merge-danger-door-two-way-over-new-mode-value (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
