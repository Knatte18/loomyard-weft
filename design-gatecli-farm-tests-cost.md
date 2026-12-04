# gatecli farm tests share one started farm

`gatecli-farm-tests-cost` · Task · enhancement, gate, farm, testkit · draft

Depends on: [`finalize-tiers-off-farm`](design-finalize-tiers-off-farm.md)

## Seen (2026-12-04, a whole tier2 run on Neve)

`internal/gatecli` takes 88 s of a 364 s tier2 run, most of it in farm tests that each start a real listener and server:
`TestFarmRunMatchesLocalAndSeesTheWorktree` 85 s, `TestFarmRunGetsTheModulesItLacks` 83 s, `TestFarmListenerLifeCycle` 73 s,
`TestFarmRunSurvivesAStalledClient…` 66 s, `TestFarmListenAuthenticatesTheFarm` 62 s and `TestRunFarmAttempt` 55 s, about 425 s of test time together.
Every landing gate and bisection probe pays it.

## Idea

Cut these tests' cost the way `fabricengine`'s were cut: share one started listener and farm server across the tests that only need a live farm,
start a fresh one only for the tests that judge its start or its loss, and run the farm's dependency fetch once per package.
Keep every assertion; measure the package before and after on the same machine and put both numbers in the change description.
