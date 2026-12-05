## Goal

```markdown
Follow-up the arbiter of `report-landed-extract-hangs` left open when it accepted that run's fix (`c5686f971`).

## Seen

`lym report landed --slug <derived slug>` and its `--extract` still take tens of seconds for older derived slugs:
12.2 s for `agent-builds-trimpath`, 41.6 s for `drift-child-error-in-halt` (the arbiter's timings, not measured again).
The cost is parsing each board commit in the slug's span for the time join in `readLandings` (`internal/reportengine/landings.go`).

## Work

Make both finish in seconds for those slugs. Candidates:

- skip the derived landing join on the `--extract` path, since `ExtractLanded` reads only `LandedRun.TagCommit`;
- bound the time join's board read while keeping the one-slug listing in agreement with the listing of every slug.

Read the `c5686f971` commit message first: a one-slug listing can already differ from the whole listing in two mis-join cases.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - one-slug-time-join-clash-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
