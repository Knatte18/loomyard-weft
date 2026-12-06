```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds or moves, I looked for the test that would fail if it broke.

**Per critical behaviour, the test that pins it, or none**

- **`farmcore.RunBar`, the order and rules of every placement bar:** pinned by `TestRunBar` (`internal/farmcore/placement_test.go`).
- **`farmBar` turning `gatecli` state into `RunFacts`:**
  - Pinned by `TestFarmBar` rows: `Overlay`, `FarmLanguage`, `VSTest`+`ResultsFile`, `JUnitResults`+`Invocations`, `KeptOffFarm`/`FarmAsked`, and the dependency cause.
  - `FarmEnabled`: pinned live by the fallback row "a --host farm call with the farm disabled says why" (`farmroute_integration_linux_test.go:188`).
  - `Plain`: pinned live at `test_integration_test.go:2617`.
  - **None** for `MemoryCap`, `Checkout`, `Inherited`, `Copies`, `BuildOnly`, `HostLocal`, `ListenSet`, `InHub`, or `VSTest` with more than one invocation.
- **`farmcore.MayStartListener`:** pinned by `TestMayStartListener`. Its wiring in `run.go:217` (a hub with the farm off or no listen address starts no listener): **none**, since the diff deletes `stayLocalWithoutAFarm`.
- **`farmcore.StartDue`:** pinned by `TestStartDue`. Its wiring in `farmssh.go:535`: no direct test. It is not critical: a wrong start only retries SSH.
- **`StartRetry` in `awaitedDial` and `farmExpectBound`:** pinned by `TestListenerLeaserFarm_ACallThatAsksForTheFarmAwaitsAnExpectedDial`, row "AStartARetryAgoIsNotAwaited".
- **`farmcore.ListenRefusal`:** pinned by `TestListenRefusal`. Its wiring in `runFarmListen` covers refusals only. PATTERN-refusal-way-forward makes an unreached refusal no finding.
- **`farmcore.ListenerDrain`:** pinned by `TestListenerDrain`. The conversion in `listenerDrainCause` of `farmwire.Toolchain` into `Provisioned`/`Anchor`, and of the digests and addresses: **none**, since `TestListenerDrainCause` is deleted.
- **Token proof, with no token in any output:** pinned by `TestFarmListenAuthenticatesTheFarm`, through the wrong-token server and the listener side. It covers what the dropped changed-token restart showed.
- **Shared-farm flows** (stalled client and carried pass, wait moving to this machine, cut-server rerun with down reason, lost listener): pinned by `TestFarmFlowsOnOneLiveFarm` subtests. Each counts its records from its own start.
- **Modules flow restoring the fixture:** its own `t.Cleanup` in `getTheModulesItLacks`. Later flows that pass on `./pkg` show it worked.

**Findings**

1. **MEDIUM, design.** `internal/gatecli/farmroute_test.go:73`, `TestFarmBar`.
   - **Summary:** No test pins how `farmBar` fills `MemoryCap`, `Checkout`, `Inherited`, `Copies`, `BuildOnly` and `HostLocal`, nor the cause text for those bars. A wrong mapping, such as `MemoryCap: run.tier.MemoryMB == 0`, would send a capped tier, or a temp-checkout run whose paths only this machine holds, to the farm. That run loses its cap or gives a wrong verdict.
   - **Evidence:** The base `TestFarmBar` rows for temp checkout, plain worktree, memory cap, build only, local host and vstest with two invocations are removed (diff 003, lines 536–563). The live `stayLocalWithoutAFarm` checks of inherited slot, memory cap and copies are removed (diff 004, lines 42–102). A grep finds none of those cause strings in any test but `farmroute_test.go`, and there only as a field comment (line 65).
   - **Fix:** Put the tier0 `TestFarmBar` rows back for checkout, memory cap, build only, local host and vstest with two invocations. Add inherited and copies rows through `execution.inherited` and `request.copies`. They cost microseconds at tier0.

2. **MEDIUM, design.** `internal/gatecli/farm.go:281`, `listenerDrainCause`.
   - **Summary:** No test reaches the conversion of the provisioned and anchor `farmwire.Toolchain` values, the listen addresses and the token digests into `DrainFacts`. A swapped `Provisioned`/`Anchor` would make the "not read at start" check misfire. A listener would then keep serving under a toolchain it did not provision, and farm runs would give wrong verdicts.
   - **Evidence:** The diff deletes `TestListenerDrainCause` (diff 003, lines 249–291). `TestListenerDrain` in `internal/farmcore/listener_test.go:424` covers only the rule, not the gatecli conversion.
   - **Fix:** Keep one tier0 table test of `listenerDrainCause` over the same rows, asserting the drain and the cause it names, or fold those rows into an existing gatecli tier0 test.

3. **LOW, design.** `internal/gatecli/run.go:217`.
   - **Summary:** No test pins that a gate call in a hub with the farm off or no listen address starts no listener. That is the facts wiring into `MayStartListener`.
   - **Evidence:** The diff deletes `stayLocalWithoutAFarm`'s `requireNoListener` (diff 004, lines 51–64). A grep finds no remaining test of `ensureFarmListener` or of that state.
   - **Fix:** None needed. A stray listener in an unpaired hub loses no data and lands no wrong code, so this is not critical.

The diff adds no narrow tests that one broad test could hold. The four `farmcore` tables are one table per decision, and no expected value comes from the code under test. I created no throwaway repositories.

Tool calls:
- Grep for the dropped cause strings and listen-refusal tests: the manifest held no search of remaining coverage.
- Grep for those strings in `farmroute_test.go`, for listener-start tests and for `TestEnsureFarmToken`: to confirm the first grep's hit and to check what the summary says covers the corrupt token.
