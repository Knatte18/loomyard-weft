## Goal

```markdown
## Seen (2026-12-04, a whole tier2 run on Neve)

`internal/gatecli` takes 88 s of a 364 s tier2 run, most of it in farm tests that each start a real listener and server:
`TestFarmRunMatchesLocalAndSeesTheWorktree` 85 s, `TestFarmRunGetsTheModulesItLacks` 83 s, `TestFarmListenerLifeCycle` 73 s,
`TestFarmRunSurvivesAStalledClient…` 66 s, `TestFarmListenAuthenticatesTheFarm` 62 s and `TestRunFarmAttempt` 55 s, about 425 s of test time together.
Every landing gate and bisection probe pays it.

## Idea

Cut these tests' cost the way `fabricengine`'s were cut: share one started listener and farm server across the tests that only need a live farm,
start a fresh one only for the tests that judge its start or its loss, and run the farm's dependency fetch once per package.
Keep every assertion; measure the package before and after on the same machine and put both numbers in the change description.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-04): Measurement calls

Decision: At most three whole tier2 calls of ./internal/gatecli with --host local, one at a time in the foreground: one before any edit on the base, one after the change, and at most one repeat after a fix.

Rationale: The entry asks for a before and after measurement on the same machine; three calls of one package keep the load on Neve small.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - F2 (class decision, severity MEDIUM, open in rounds 1)
  - farm-dependency-fetch-not-once-per-package (class decision, severity MEDIUM, open in rounds 1)
  - package-measurement-does-not-show-cut (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
