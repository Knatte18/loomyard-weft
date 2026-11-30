## Goal

```markdown
## Seen

`docs/research/gate-cpu-study.md` (2026-11-30):

- On 10-31, 72 to 92 % of a tier's package results were cached, and a tier0 run of about 120 packages took 10 s at the median.
  One of 214 packages with no other run beside it now takes 43 s.
- Since `89b5434fc` (11-08) every tier runs with `-count=1`, so no result is cached and every package in scope is linked and run again.
  It was turned off because the logs of hub-building tests grew the cache to about 750 GB.
- Since `6c5727df0` (11-01) the tiers share one test binary per package and `LYM_TEST_TIER` picks the tier.
  Go keys a cached result's list of read files and environment variables by binary and arguments alone,
  so tier0 and tier2, which pass the same arguments, overwrite each other's entry and the next lookup misses.
  tier1 kept its cache because its own `-timeout=20m` gives it its own entry.
- Go skips linking a binary whose cached result still holds, so a lost result also costs the link.
- The study ruled out the shared `TestMain` (about 3 s of wall) and the `gate.yaml` edit as large causes,
  so going back to per-tier build tags is not the fix.

## Idea

- Give each tier its own `go test` arguments, so tiers stop overwriting each other's cache entry.
- Let a tier opt out of `-count=1` in its config, and turn it off for tier0 first.
- tier0 tests build few hubs, so their logs should stay small: measure the cache growth over some days before keeping it, beside the one-day trim `lym cleanup` got in `d6bf845b0`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - inherited-count-flag-disables-test-cache (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
