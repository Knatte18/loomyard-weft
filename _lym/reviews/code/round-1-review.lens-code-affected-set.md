```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked what the diff forces outside the lines it touches: callers, docs, fixtures, rule files and comments.

**Affected set, per change**

- **Four top-level tests removed** (`TestRunFarmAttempt`, `TestRunFarmFallsBackAndRerunsLocally`, `TestFarmRunMatchesLocalAndSeesTheWorktree`, `TestFarmRunGetsTheModulesItLacks`) and **`TestFarmFlowsOnOneLiveFarm` added.** I searched the whole tree outside `_lym/`, `.lym/` and `.scratch/` for the old names, including docs, gate config, budget-exempt lists, the test-redundancy report and `//testtiming:keep` markers. No stale reference is left. Covered.
- **`farmRig.startFarm` split into pairing plus a new `farmRig.connect`.** Callers of `startFarm`: the .NET tests (`farmdotnet_integration_linux_test.go:223`, `farmdotnetumask_integration_linux_test.go:26`), `replaceTheListenerAfterItsActiveRun` (`farmrun_integration_linux_test.go:566`), the stalled-client test (`:926`) and the status test (`:1029`). All still get the same behaviour, since `startFarm` still pairs, connects and returns `r.server`. Covered.
  - The `farmRig` field docs and the `reconnect` doc still say only `startFarm` sets `port` and `server`. That is now false: see finding 1.
- **File-header comments of `farmattempt_`, `farmroute_` and `farmrun_integration_linux_test.go` rewritten.** The four own-farm tests the `farmrun` header names do sit in that file (`:391`, `:897`, `:1025`; the authentication test is in `farm_integration_linux_test.go:217` and is not claimed there). Covered.
- **Matching flow's local half now passes `--host local`.** This relies on `hostFlag` (`farmroute.go:27`) and `beamsetting.GateHostLocal`. In `farmBar` (`farmroute.go`), `placeOn == GateHostLocal` bars the farm, and `asksForFarm` is false, so no stay line is printed and the local log stays comparable with the farm log. Covered.
- **The `prebuiltCarriesTheCallersIdentity` comment** "Tier6 has no run on record" (`farmrun_integration_linux_test.go:774`) still holds. The fallback rows write their records to their own `t.TempDir()` run log directory (`farmroute_integration_linux_test.go`, `runFallbackCase` `runLogDir`), not to the hub's. Covered.
- **PATTERN rules**
  - `PATTERN-test-speed` "Tests run in parallel": the shared test's subtests run serially, and the shared state is named in the `TestFarmFlowsOnOneLiveFarm` doc and in the `runAttemptRows` loop comment. Covered.
  - `PATTERN-test-isolation`: the farm server is still started only through `lymbin.StartFarm`, via `startServer`. Covered.
  - No declared PATTERN changes, so nothing to land.
- **Commit message** (`ddb5f205b`): it carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed by this lens. Its account matches the diff. Covered.

**Findings**

1. **LOW, consistency.** `internal/gatecli/farmrun_integration_linux_test.go:82-85` and `:247`: the `farmRig` field docs say `server` is "the farm server startFarm or reconnect last started" and `port` is "the listener port startFarm paired on". The `reconnect` doc says it reconnects "on the listener startFarm paired". After the diff, `connect` also sets `server` (`:243`), and `TestFarmFlowsOnOneLiveFarm` sets `port` by calling `pair` directly (`:619`). Those docs no longer describe every writer.
   - Fix: describe the fields by what they hold (the last farm server started, and the port the rig paired on) instead of naming `startFarm`.

Tool calls:
1. grep across the repository for the removed and added test names, and for comments naming `startFarm`. My context held no repo-wide search for references to the renamed tests.
2. grep of the `TestFarm*` and `TestRunFarm*` declarations in `internal/gatecli`, to check that the `farmrun` file header's claim about which own-farm tests live in that file holds.

No throwaway repositories created.
