## Goal

```markdown
## Seen (2026-12-04, upkeep-on-farm Code-Bouncer round 1, F1 and F4)

`upkeep-on-farm` keeps an upkeep farm pass whose tests skip for any program `missingToolSkip` matches, with no end condition.
Today that lets the three .NET upkeep tests that start a test farm of their own skip on the farm for "dotnet is not on PATH".
Once `farm-dotnet-on-path` puts dotnet on the farm, such a skip would still pass silently.
The three tests were also never shown to pass inside a farm run, nor given a skip that names why a test farm cannot start there.

## Idea

Tie the standing of a missing-program skip to the toolchains the farm reports, so a skip for a program the farm carries fails the pass.
No language is named in code; the list comes from the farm or a config key.
Then run the three .NET farm tests inside a farm run once: either they pass, or they skip with a reason naming why a nested test farm cannot start on the farm.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-04): Farm proof of the three .NET farm tests

Decision: Run the named upkeep call on the farm once, and at most once more to confirm an added skip; include tier2 if two of the tests are tier2. The root-mode test's dpkg-lock failure belongs to farm-rootmode-test-apt-lock and is not fixed here.

Rationale: The entry asks for the farm proof; the dpkg-lock bug has its own task.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - stencil-tool-skip-no-failure-contradiction (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
