```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds, find the test that would catch it breaking, and flag redundant narrow tests.

**Per critical behaviour, the test that pins it:**

1. **A farm-pinned run stays on the farm even when this machine would finish first.**
   - Pinned by `TestChooseMachine` row `PinnedToTheFarmWaitsThereThoughThisMachineFinishesFirst` (`internal/gateslot/chooser_test.go:234-243`).
   - With waiting on the farm, a local finish of 100s and a farm finish of 160s, `movesTo` would move the run to local without the pin. The row therefore fails if the pin is dropped.
   - Its expected finishes are literals, not computed the way the code computes them.
2. **A farm-pinned run waits locally when no farm is a candidate, so a gate never waits on an absent farm.**
   - Pinned by `TestChooseMachine` row `PinnedToTheFarmWithNoFarmCandidateWaitsLocally` (`chooser_test.go:244-249`).
   - If someone applied the pin before the `p.Farm == nil` return, this row would fail.
3. **`local` never routes a tier to the farm.**
   - Pinned by `TestFarmRoute` row "a call whose host is local stays local" (`internal/gatecli/farmroute_test.go:35`).
4. **`beam.gate_host` values are checked: an unknown value is refused naming the key, the values and the way forward, and a valid one loads.**
   - Pinned by the two new `TestLoadConfig` rows (`internal/dobbyengine/config_test.go:82-83`).
   - These rows match the file's existing convention of one load row and one refusal row per key.
5. **The value is inherited task, then project, then P0, then the template's `auto`.**
   - No gate_host-specific test. `LookupGateHost` is a pass-through to the shared `lookupTaskSetting`, whose chain walk the existing tests in `internal/dobbyengine/tasksetting_test.go` already cover for other keys (window_placement at :177, plan_ahead at :366).
   - No finding: gate_host adds no new walk logic.
6. **`e.placeOn == farm` sets `placement.Pinned` in `weighMachines`, the `--host` flag reaches the detached runner's call key through `words`, `flagShapeRefusal` refuses a bad `--host`, `gateHost` falls back to `auto` on a lookup error, and the listener is skipped under `local`.**
   - No test for any of these.
   - None of them, if broken, lands wrong code, loses data or corrupts a record or run state; a break only puts a tier run on another machine or prints a refusal. Under the rubric these are single cases, branches or refusals, so none is a finding.

**Findings**

- **NIT, consistency, `internal/gatecli/farmroute_test.go:36`.**
  - Summary: the row "a call whose host is farm goes" pins no behaviour that the row "a go-json tier goes" (`farmroute_test.go:30`) does not already pin.
  - Evidence: `farmRoute` (`internal/gatecli/farmroute.go:113`) tests only `e.placeOn != beamsetting.GateHostLocal`, so `farm` and `""` take the same path.
  - The farm-specific behaviour, the pin, lives in `ChooseMachine` and is already covered by the two `TestChooseMachine` rows.
  - Fix: drop the row, or fold `GateHostFarm` and `GateHostAuto` into the existing "goes" case.

No throwaway repositories were created.

Tool calls:
1. Grepped the `_test.go` files for generic per-key tests and read the head of `TestLoadConfig`, to check whether per-key load and refusal rows are the convention and whether a shared lookup test already covers inheritance. The manifest held neither `config_test.go`'s existing rows nor `tasksetting_test.go`.
