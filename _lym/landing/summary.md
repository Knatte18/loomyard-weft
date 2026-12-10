# gatecli: farm-rig tests at landing only, shorter injected waits

`internal/gatecli`'s tier1 time in a task's own gate stayed above its 20 s target.
The study at `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md` traced most of it to four farm-rig tests.
Each takes 4 of the package's 12 heavy-tree units, so the light tests queued behind them for 10 to 16 s.
This change acts on the study's ranks 1 and 4.

## What changed

- **Farm-rig tests leave the task gates.**
  `TestFarmWorktreeFlowsOnOneLiveFarm`, `TestFarmLeaseFlowsOnOneLiveFarm`, `TestFarmListenerLifeCycle`
  and `TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns` now carry `//lym:only parent-align finalize`.
  They still run at landing, so a break of the farm path stops before `main`.
  The light farm tests (`TestFarmPair`, `TestFarmListenAuthenticatesTheFarm`, `TestStartScript`, `TestFallbacksOverAScriptedFarm`)
  stay in every gate.
  `pattern/PATTERN-test-speed.md` records the rule beside the `cmd/lym` landing guards.
- **The detached-run join waits only as long as it must.**
  In `TestGateTest_DetachedRun_FrontLifeCycle`, the joining call's cap was a fixed 4 s.
  It now ends `joinMargin` (500 ms) past the lease the first call wrote, read from the run's lease file.
  The step still proves that the run outlives the first call's lease only through the join.
- **The tier timeout row takes a 1 s unit, not 3 s.**
  `TestGateTest_LiveFlowsOverOneHub`'s "a tier that outlives timeout_min" row now matches the 1 s unit
  that `TestGateTest_FailureAndObserverFlows`'s timeout row already used against the same stand-in.
- **`TestRunBuild` no longer races real time on rows that must not time out.**
  `AFailedBuildIsNotRerun` failed at a load of 16.6 with "build exceeded timeout_min 200ms".
  Rows that must not time out now take a one-minute unit; only `ABuildThatOutlivesItsTimeout` keeps 200 ms.
- The study's preamble and index entry now say ranks 1 and 4 are built and the rest are open.

## Design decisions

- `joinGrace` stays 3 s.
  It has to outlast the runner's start on a loaded machine before the first call's lease lapses,
  so it is a bound that must not be reached, and shortening it would trade seconds for flakes.
  The join cap is the wait the test could drop, so it is now computed from the lease instead of fixed.
- The 1 s timeout row in `TestGateTest_FailureAndObserverFlows` keeps its unit.
  Below 1 s the timeout can kill the stand-in before it records itself, which the row's assertions read.

## Measurements

`lym gate test --gate darn-write --host local ./internal/gatecli`, test time of the package's binary.
Each call followed a read of the hub's gate status.

| Side | Call | Package test time | Wall | Beside another gate run | Load |
|---|---|---|---|---|---|
| Before | 1 | 41.9 s | 48.2 s | none | 28 |
| Before | 2 | 57.2 s | 59.6 s | another worktree's tier2 run | 30 |
| After | 1 | 26.6 s | 46.8 s | the same tier2 run | 28 |
| After | 2 | 23.8 s | 26.0 s | none | 31 |

- Like for like, the package fell from 41.9 to 23.8 s alone and from 57.2 to 26.6 s beside a tier2 run.
  At this load it is still above the 20 s target.
  The study's 11.5 s for the same tests ran at a load of 23.
- The tests a task's gate runs fell from 1245 to 1215.
- The timeout row ran 3.10 and 3.46 s before, and 1.34 and 1.19 s after.
- The join step ran 4.68 and 4.76 s before, and 4.86 and 5.14 s after.
  At a load near 30 the runner's start used most of the lease, so the computed cap saved nothing measurable.
  Two calls a side at this load cannot show a difference under a few seconds.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
