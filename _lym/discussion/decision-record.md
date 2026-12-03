## Goal

```markdown
## Seen (2026-12-03 ~11:25 UTC)

`lym claude account show` printed for account B:
"admits no session: five_hour forecasts 99.5% with the session, over the target of 95%, blocked until 2026-12-02T17:00:00Z".
The refusal itself is right, but the "blocked until" time is a day old; the five-hour window resets 2026-12-03T12:30:00Z.

## Idea

The "blocked until" time is derived from the current refusal: the reset of the window that refuses, not a stored value from an earlier block.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - accounts-reference-doc-describes-stored-block (class consistency, severity MEDIUM, open in rounds 1)
  - five-hour-refusal-without-live-reading-reports-fabricated-reset (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
