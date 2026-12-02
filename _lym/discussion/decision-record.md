## Goal

```markdown
## Seen (2026-12-01)

Since 4dc99a25d (2026-11-30) tier2 also runs the tier0 and tier1 tests (`covers: [0, 1]`), so Finalize runs one tier of about 315 s where it ran three.
tier0 has the Go test result cache back since c8da29a65 (`test_cache: true`), but tier2 has none,
so Finalize, which now runs only tier2, reruns every tier0 and tier1 test that an earlier gate of the same tree already passed.

## Idea

Let a tier that covers lower tiers use the test result cache for the covered tiers' tests,
or run the covered tiers with their own cache settings inside the covering tier's call,
so Finalize gets the cache hits tier0 already has.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - covered-tier-without-args-admitted (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
