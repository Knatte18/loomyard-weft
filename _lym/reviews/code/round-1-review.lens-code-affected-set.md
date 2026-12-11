```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the affected-set lens: everything outside the changed lines that calls, reads, asserts or documents what the diff changes.

**Affected set per change**

- **`beamsetting.GateHostValues` and `GateHostFarmFirst` (the values list).** Readers:
  - Covered:
    - config validation and the refusal test (`internal/dobbyengine/config_test.go`)
    - `LookupGateHost` doc and `ConfigSpec` doc comment
    - `template.yaml` comment
    - `--host` help and `testRequest.host` comment (`internal/gatecli/cli.go`)
    - `gateHost` doc (`internal/gatecli/farmroute.go`)
    - `farmdoc.go`
  - Checked, no value list to update: `docs/gate-farm.md`, `docs/python-hub.md`, `docs/typescript-hub.md`, `internal/boardcli/cli.go:729`, `internal/dobbyengine/doc.go:411`, `pattern/PATTERN-config-layers.md:151`, `internal/gateslot/template.yaml:17`.
  - **Not covered:** the `execution.placeOn` field comment, `internal/gatecli/run.go:536`.
- **`Placement.FarmFirst`, `Choice.FarmFirst`, `ChooseMachine` and `farmHasFreeSlots`.**
  - Covered: `weighMachines` (sole caller), `moveLine`, `TestChooseMachine`, the `gateslot` doc, the `farmdoc.go` doc.
  - `localPickLine` and `placed` need no change.
- **`ChoiceRecord.FarmFirst` (`farm_first` JSON).**
  - Covered: written through `Placement.Record`, test in `TestPlacementRecord_KeepsTheInputsThatDecideThePick`, and the run record JSON (`runlog.go:164`, `PlacementRecord.Choice`).
  - **Not covered:** `lym gate report` (`internal/gatecli/report.go`) renders no placement or choice field at all.
  - **Not covered:** the `notePlacement` trace line (`internal/gatecli/farmroute.go:283`) logs `pinned` but not `farm_first`.
- **`HubSettings.Farm` semantics, `readHubSettings` signature and `farmText` → `readFarmSetting`.**
  - Covered: the sole caller `BeamModes`, `TestBeamModes`, the `hubgeom` doc, the `boardengine` doc and render, `TestRenderToDisk_ShowsTheHubSettingsRows`, and `docs/overview.md:540`.
  - No other test asserts `Farm: "on"`: searched `internal/hubgeom`, `internal/boardcli`, `internal/boardengine` and `docs`.
- **`BoardSettingKeys` gains `GateHostKey`.** Reader is `configcli.touchesBoardSetting`, covered. `gate.farm` was already listed through `gateslot.FarmKey`.
- **Commit messages and departures:** no `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailers, and none is needed.
- **Declared PATTERN changes:** the directive declares none.

**Findings**

1. **MEDIUM**, class `design`.
   - Location: `internal/gatecli/report.go` (`reportCmd`, `runReportVerb`).
   - Summary: the record asks that the placement record name farm-first "so `lym gate report` and a run record show it". The diff only adds `farm_first` to the run record JSON, and `lym gate report` reads no placement or choice field, so the report does not show it. The summary also claims "a run record and the report built from it show what placed the run", which the diff does not bear out.
   - Evidence: `internal/gatecli/report.go:39-56` (Long help lists slug, gate key and host totals and nothing about placement). The earlier grep for `Placement` and `pinned` in `report.go` found nothing. Decision record, "The change", bullet 4.
2. **LOW**, class `consistency`.
   - Location: `internal/gatecli/run.go:536`.
   - Summary: the `placeOn` comment still reads "auto, local or farm". The record asks that every help and doc text listing `beam.gate_host`'s values gain farm-first.
   - Evidence: `internal/gatecli/run.go:536`, from the grep for "auto, local or farm".
3. **LOW**, class `consistency`.
   - Location: `internal/gatecli/farmroute.go:283` (`notePlacement`).
   - Summary: the "tier run placed" trace logs `pinned` from the choice record but not the new `farm_first`. A trace reader cannot tell a farm-first pick from a weighed one, though the figures in the same line would suggest the weighing decided.
   - Evidence: `internal/gatecli/farmroute.go:279-292`.

**Tool calls**

1. Grep of the tree for `gate_host` files, Farm-row assertions and the old value list: the manifest lacked the doc, skill and test readers outside the diff.
2. Grep of each `gate_host`-naming file found: to check whether each enumerates the values or describes the Farm row.
3. Grep of `docs/gate-farm.md` for the host values, and of `boardcli`/`template.yaml` for farm text: to confirm whether the main farm doc lists the values.
4. Read of `docs/gate-farm.md` lines 296–316: to confirm the placement paragraph names no value list.

I created no throwaway repository.
