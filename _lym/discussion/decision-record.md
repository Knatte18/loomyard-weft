## Goal

```markdown
Three gate fixes in `internal/gatecli`, with the `internal/planparser` target fix B1 names.

## Scoper none skips a nested module silently (issue #489)

A tier0 call on a farm rig whose hub declared no scoper ran no nested Go module, and nothing on stderr said so.
A run can pass with tests never run.

When the scoper is `none` and the named targets reach a nested Go module that is then not run,
say so on stderr or in the result, naming the `scoper: go` setting.

## Card gate passes extensionless renames to go test (issue #488)

A card that lists extensionless data files (`neve-status`, the probe recordings) as renames made the gate pass each to `go test` as a package.
Tier0 failed on all of them, and no change to the card's code could clear it.

Confirm that the `internal/planparser` fix lands on main with a test for renamed extensionless files,
so that only Go package targets reach `go test`.

## Race in the place-tier farm-lost test (issue #486)

`TestPlaceTier_FarmRequestLostWithTheFarm` (`internal/gatecli`) hung a gate for the tier's timeout, through a race in the test's fake.
Raising `choicePeriod` in `farmchoice_test.go` is a timing change and may leave the race in place.

Remove the race in the test's fake,
and make the test fail quickly when the fake's event is missed instead of blocking until the tier timeout.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - farm-refusal-case-passes-without-refusal-handling (class design, severity MEDIUM, open in rounds 1)
  - nested-module-dirs-fix-untested (class design, severity MEDIUM, open in rounds 1)
  - unrun-module-line-reaches-non-none-rows (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
