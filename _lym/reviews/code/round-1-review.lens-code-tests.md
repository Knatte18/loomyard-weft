```yaml
lens: code-tests
outcome: reported
```

Task: review the diff through the code-tests lens. That means pinning each critical behaviour to a test, and checking for narrow tests that a broad one could hold.

**Per critical behaviour, the test that pins it:**
- **No production behaviour is added or fixed.** The diff touches only `_test.go` files in `internal/gatecli`, so it has no new behaviour that needs a test.
- **Farm attempt results** (no-verdict, fallback, memory stop, timeout, runner crash, stray file): still pinned by every row of `runAttemptRows`, run under `TestFarmFlowsOnOneLiveFarm/FarmAttempt` (`farmattempt_integration_linux_test.go:177-330`). The rows and checks are the same as before.
- **Fallback placement and the local rerun:** still pinned by every row of `fallbackCases()`, run through `runFallbackCase`. The 4 no-farm rows run under `FallsBackWithNoFarm` and the 5 farm rows under `FallsBackAndRerunsLocally` (`farmrun_integration_linux_test.go:622-637`; `farmroute_integration_linux_test.go:117-330`). The assertion body moved without change.
- **A farm run matching a local one, the caller's build identity, and the worktree a run sees:** still pinned by `matchLocalAndSeeTheWorktree` (`farmrun_integration_linux_test.go:646-737`), which still calls `prebuiltCarriesTheCallersIdentity` and `seeTheWorktree`. The local half now passes `--host local` (`:689`), so it no longer covers "auto with no farm keys stays local". `stayLocalWithoutAFarm` in `TestFarmListenerLifeCycle` (`:411-466`) covers that path, so nothing critical lost its test.
- **Modules sent to the farm, and the run kept here when they cannot be got:** still pinned by `getTheModulesItLacks`, run under `GetsTheModulesItLacks` (`farmmodules_integration_linux_test.go:102-192`). It is the same as before.
- **`farmRig.connect`, split out of `startFarm`:** it is a test helper, not a behaviour. Every flow that connects a farm exercises it.

**Narrow tests the diff adds that one broad test could hold:** none. The diff merges four top-level tests into the one broad `TestFarmFlowsOnOneLiveFarm` and adds no test function. `runFallbackCase` and `runAttemptRows` are row runners, not separate tests.

**Findings:** none.

**Tool calls:** none. My inherited context already held everything this lens needed. I created no throwaway repository.
