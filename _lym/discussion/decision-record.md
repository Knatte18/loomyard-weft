## Goal

```markdown
From `docs/research/run-time-savings-study.md`, rank 5.

In the week of 2026-12-05 to 2026-12-11, 106 landed darn runs had a failing Finalize tier 2 test outside `cmd/lym` and `internal/pattern`, and 45 of 296 landings carry a `## Flaky test failures` section.
Recurring by distinct run: `internal/areacli` `TestArea` (14, timeouts on a live tmux server or a supervisor record), `internal/farmserve` `TestRunnerMode` (11, killed by its memory cap), `internal/autonomyengine` `TestModule_RelaysAQuestionThroughTheOrch` (8), `internal/gatecli` `TestGateTest_DetachedRun_FrontLifeCycle` and `TestFarmFlowsOnOneLiveFarm` (6 each), `internal/loomcli` `TestSmokeProviderlessHubFlows` (6).
A failure that passes on its re-run costs that re-run; one that fails twice costs a landing fixer session and a second whole-tree call.

Change: fix those tests one by one, `TestArea` and `TestRunnerMode` first.
Saving: rough, 0.5 to 1 minute a run.
Size: small per test.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - holdergone-step-passes-via-chaser (class design, severity MEDIUM, open in rounds 1)
  - no-root-cause-trailer (class consistency, severity MEDIUM, open in rounds 1)
  - smoke-providerless-unaddressed (class scope, severity MEDIUM, open in rounds 1)
  - testarea-named-failures-open (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
