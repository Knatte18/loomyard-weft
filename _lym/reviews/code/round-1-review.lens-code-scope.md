```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the board entry's goal points and the parent's added decision.

**Per change**

- **C1: an upkeep call with no `--host` is placed on the farm.** `upkeepOnFarm`, plus the `gateHost` early return in `internal/gatecli/farmroute.go:166-171` and `:254-260`. Traces to G1, the "whatever `beam.gate_host` says" part.
- **C2: an upkeep call overrides a tier's `farm: false`.** The `farmBar` case and its message, `internal/gatecli/farmroute.go:159-161`. Traces to G1, the "whatever a tier's `farm: false` says" part.
- **C3: an upkeep call's farm pass stands despite skips for a missing program.** The `toolSkipsStand` parameter of `farmRerunCause` and the `runFarm` call that passes it, `internal/gatecli/farmroute.go:338` and `:385-402`. Traces to G1 ("on this machine only when no farm is reachable") and to A1's second sentence, which accepts keeping a farm pass whose tests skipped for "dotnet is not on PATH".
- **C4: docs and comments updated to the new placement.** `farmdoc.go`, the doc comments of `asksForFarm`, `gateHost`, `runFarm`, `farmRerunCause` and `farmBar`, `gateslot.Tier.NoFarm`, and `docs/gate-farm.md:143-145`. Forced by C1–C3, which made the old text stale.
- **C5: tests.** The `TestFarmBar` upkeep rows, `TestGateHost_AnUpkeepCallWithNoHostGoesToTheFarm`, and the `TestFarmRerunCause` rows with `toolSkipsStand`. Forced by C1–C3.

No change in the diff lacks a trace.

**Per decision**

- **G1 (upkeep tiers go to the farm whenever one is up, and run on this machine only when no farm is reachable):** built by C1, C2 and C3, with C4 and C5 following from them.
- **G2 (upkeep tests that start a test farm of their own pass when the call runs on the farm, or get a skip naming why):** no change builds it.
- **G3 (show it with an upkeep call whose placement names the farm):** dropped by A1. The summary's "To check by hand" section describes the live call as a check once a deployed build carries the change, which is what A1 asks for.
- **A1 (no live upkeep call, no lym of your own; a farm pass with dotnet skips is accepted while farm-dotnet-on-path is in flight):** built by C3 and by the summary's design decision and check-by-hand section.

**Findings**

1. **MEDIUM, class `scope`.**
   - Location: `internal/gatecli/farmdotnet_integration_linux_test.go:212`, the first of three test files.
   - Summary: the diff does nothing for G2. Three upkeep-marked tests start a test farm of their own, and none was checked inside a farm run or given a skip naming why it cannot run there:
     - `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`
     - `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` (`farmdotnetumask_integration_linux_test.go:20`)
     - `TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` (`farmdotnetrootmode_integration_linux_test.go:65`)
   - Evidence: today each skips on the farm only through `newDotnetFarmRig`'s "dotnet is not on PATH" (`farmdotnet_integration_linux_test.go:166-170`). That skip names the farm's missing dotnet, not why the test cannot run inside a farm run. `_lym/landing/summary.md` ("No farm-run skips are added…") leaves whether the tests pass in a farm run to separate work.
   - Why A1 does not cover it: A1 accepts keeping a farm pass with dotnet skips. It does not drop the entry's demand that these tests pass in a farm run or carry a skip naming why.
   - Fix: once dotnet is on the farm, check that each test passes inside a farm run, or add a skip naming why it cannot run there (for example a nested root-mode farm). Otherwise, the parent records that G2 is deferred.

Outside my lens: the summary's claim "The Go tests that start a test farm already pass in farm runs" is not shown by the diff. The handler's claims check covers it.

**Tool calls**

1. Grepped `internal/testkit/lymbin` for `StartFarm` and `StartRootFarm` and `farmrun_integration_linux_test.go` for `newFarmRig`, for the farm-start skip conditions G2 turns on. My context lacked them.
2. Read `internal/testkit/lymbin/farm_linux.go` lines 60–170 for `StartRootFarm`'s subordinate-range skip. My context lacked it.

I created no throwaway repository.
