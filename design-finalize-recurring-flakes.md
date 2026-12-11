# Fix the tier 2 tests that fail Finalize again and again

`finalize-recurring-flakes` · Task · enhancement, gate, landing, testkit

Depends on: [`finalize-narrow-tiers`](design-finalize-narrow-tiers.md)

From `docs/research/run-time-savings-study.md`, rank 5.

In the week of 2026-12-05 to 2026-12-11, 106 landed darn runs had a failing Finalize tier 2 test outside `cmd/lym` and `internal/pattern`, and 45 of 296 landings carry a `## Flaky test failures` section.
Recurring by distinct run: `internal/areacli` `TestArea` (14, timeouts on a live tmux server or a supervisor record), `internal/farmserve` `TestRunnerMode` (11, killed by its memory cap), `internal/autonomyengine` `TestModule_RelaysAQuestionThroughTheOrch` (8), `internal/gatecli` `TestGateTest_DetachedRun_FrontLifeCycle` and `TestFarmFlowsOnOneLiveFarm` (6 each), `internal/loomcli` `TestSmokeProviderlessHubFlows` (6).
A failure that passes on its re-run costs that re-run; one that fails twice costs a landing fixer session and a second whole-tree call.

Change: fix those tests one by one, `TestArea` and `TestRunnerMode` first.
Saving: rough, 0.5 to 1 minute a run.
Size: small per test.
