# gatecli: farm-rig tests at landing only, a computed join cap

`internal/gatecli`'s tier1 time in a task's own gate stayed above its 20 s target.
The study at `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md` traced most of it to four farm-rig tests.
Each takes 4 of the package's 12 heavy-tree units, so the light tests queued behind them.
This change acts on the study's rank 1, and on rank 4 in part.

## What changed

- **Farm-rig tests leave the task gates.**
  `TestFarmWorktreeFlowsOnOneLiveFarm`, `TestFarmLeaseFlowsOnOneLiveFarm`, `TestFarmListenerLifeCycle`
  and `TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns` now carry `//lym:only parent-align finalize`.
  They still run at landing, so a break of the farm path stops before `main`.
  The five light farm tests, which hold one heavy-tree unit each or none, stay in every gate.
  `pattern/PATTERN-test-speed.md` records the rule, under a heading widened from whole-repository checks to slow checks.
- **The detached-run join waits only as long as it must.**
  In `TestGateTest_DetachedRun_FrontLifeCycle`, the joining call's cap was a fixed 4 s.
  It now ends `joinMargin` (ten lease reads, 500 ms) past the lease the first call wrote, read from the run's lease file;
  the step now fails at once when that file holds no lease.
  The step still proves that the run outlives the first call's lease only through the join.
- **`TestRunBuild` no longer races real time on rows that must not time out.**
  `AFailedBuildIsNotRerun` failed at a load of 16.6 with "build exceeded timeout_min 200ms".
  Rows that must not time out now take a one-minute unit; only `ABuildThatOutlivesItsTimeout` keeps 200 ms.
  No row waits on the minute.
- The study's preamble now reads `status: acted-on`,
  and it and its index entry in `docs/research/README.md` say rank 1 is built, rank 4 in part, and the rest are open.

## Design decisions

- `joinGrace` stays 3 s.
  It has to outlast the runner's start on a loaded machine before the first call's lease lapses,
  so it is a bound that must not be reached, and shortening it would trade seconds for flakes.
  The join cap is the wait the test could drop, so it is now computed from the lease instead of fixed.
- The tier timeout row in `TestGateTest_LiveFlowsOverOneHub` keeps its 3 s unit.
  The stand-in must start and record itself before the timeout kills it, and a loaded machine can take over 1 s for that.
  Commit `d0078f42f` cut it to 1 s and its message still says so; `5869f4707` put 3 s back, so the net diff leaves that file as it was.
- The 1 s timeout row in `TestGateTest_FailureAndObserverFlows` is outside this change and keeps its unit.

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
  The study's 11.5 s for the same tests without any farm test ran at a load of 23.
- The after calls ran the tier timeout row at a 1 s unit.
  It now keeps 3 s, which adds back the 2 s that row saved in them.
- The join step ran 4.68 and 4.76 s before, and 4.86 and 5.14 s after.
  At a load near 30 the runner's start used most of the lease, so the computed cap saved nothing measurable.
  Two calls a side at this load cannot show a difference under a few seconds.

## To check by hand

- **The 20 s target is not shown met.**
  The after figures, 23.8 s alone and 26.6 s beside a tier2 run, sit above it at loads of 28 to 31.
  Re-measure the package's tier1 with the command above at a quiet load, two calls,
  to see whether this change reaches the target or a further cut, such as the study's rank 6, is needed.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
