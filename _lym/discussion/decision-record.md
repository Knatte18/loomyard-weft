## Goal

```markdown
## Seen (2026-12-04, farm-shared-build-tier Code-Bouncer round 1, F3)

Every farm run of a `shared_build` tier runs the whole hub build first, a budget re-run on the farm included (`internal/gatecli/farmroute.go`).
The farm keeps no build output between runs, so a gate call that sends two such tiers to the farm builds twice there.

## Idea

Keep the shared build on the farm across the runs of one gate call, so the farm builds once per call and later runs reuse it.
Show it with a call that sends two `shared_build` tiers to the farm and builds once.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - call-level-build-once-not-demonstrated (class scope, severity MEDIUM, open in rounds 1)
  - failed-build-keeps-nothing-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
