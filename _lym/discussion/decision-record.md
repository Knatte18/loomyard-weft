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

## Acceptance criteria
