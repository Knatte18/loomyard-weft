```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the Goal points of the decision record.

**Decisions.** The decision record alone is the answer key. It has no `Added after Discussion` entries.
- G1: add `farm-first` to `beam.gate_host`'s values, its config validation and every help and doc text that lists the values.
- G2: under `farm-first`, a tier1-or-above run goes to the farm when the farm is a candidate and has free slots with no request queued ahead; otherwise it weighs as `auto`.
- G3: a `farm-first` run waiting locally moves to the farm at the next re-weighing once a slot frees.
- G4: the placement record names `farm-first`, so `lym gate report` and a run record show it.
- G5: the README Farm row shows `off` or the `beam.gate_host` value, with its layer.
- G6: `auto`, `local`, `farm`, pinned `--host` and `farmBar` are unchanged.
- T: the record's Tests section.

**Per change:**
- C1, `internal/beamsetting/beamsetting.go`: the `GateHostFarmFirst` constant, its entry in `GateHostValues` and the `GateHostKey` doc. Traces to G1.
- C2, `internal/dobbyengine` (`config.go` comment, `LookupGateHost` doc, `template.yaml` comment) plus the `config_test.go` rows. Traces to G1; the test rows are forced by C1.
- C3, `internal/gatecli`: the `cli.go` `--host` help, the `testRequest.host` comment and the `farmroute.go` `gateHost` doc. Traces to G1.
- C4, `internal/gateslot/chooser.go`: `Placement.FarmFirst`, `Choice.FarmFirst`, `farmHasFreeSlots`, the override in `ChooseMachine` and the `doc.go` lines. Traces to G2 and G3.
- C5, `internal/gatecli/farmchoice.go`: `weighMachines` sets `FarmFirst` for tier1 and above, and `moveLine` gets a farm-first branch, plus `farmdoc.go`. Traces to G2 and G3; the `moveLine` branch is forced by C4.
- C6, `ChoiceRecord.FarmFirst` (`farm_first`), set in `Placement.Record`, plus its `TestPlacementRecord` row. Traces to G4, which it builds only in part (finding 1).
- C7, `internal/boardengine`: the Farm row goes through `settingText` with `RootSubject`, plus the `HubSettings.Farm` doc, the `doc.go` lines and the renamed render test's rows. Traces to G5 and T.
- C8, `internal/hubgeom`: `readFarmSetting`, `farmEnabledSetBy`, the new `readHubSettings` signature, `GateHostKey` added to `BoardSettingKeys`, `doc.go` and the `TestBeamModes` change. Traces to G5; `BoardSettingKeys` and the test change are forced by C8 itself (a `gate_host` write must re-render the board).
- C9, `docs/overview.md` farm-row text. Forced by C7 and C8.
- C10, the `TestChooseMachine` farm-first rows. Traces to T: two rows were asked for, five were added. Whether the extra rows earn their place is test economy, which another lens owns, not scope.

No change traces to no decision.

**Per decision:**
- G1: C1, C2, C3. Partial: one listing was missed (finding 2).
- G2: C4, C5.
- G3: C4, C5.
- G4: C6. Partial (finding 1).
- G5: C7, C8, C9.
- G6: no change needed. `farmBar` and the `Pinned` path are untouched, and `weighMachines` sets `Pinned` only for `farm` and `FarmFirst` only for `farm-first`.
- T: C4–C8's tests.

**Findings**

1. **MEDIUM, scope.** `internal/gateslot/chooser.go:132` (`ChoiceRecord.FarmFirst`).
   - Summary: G4 asks that the placement record name `farm-first` "so `lym gate report` and a run record show it". The diff adds the field to the run record only. `lym gate report` renders no placement field, `pinned` included, so a `farm-first` placement still does not show in the report. The trace line in `notePlacement` also logs `pinned` but not `farm_first`.
   - Evidence: `internal/gatecli/report.go:39-58`. The Long help totals runs per slug, gate key and host, and the earlier grep found no `Placement`/`Choice` read in `report.go`. `internal/gatecli/farmroute.go:283` logs `"pinned", choice.Pinned` with no `farm_first`. The record's Goal, "The change", 4th bullet.
   - Fix: make `lym gate report` show `farm_first` placements (for example a count per row), and add `farm_first` to `notePlacement`'s trace fields. Alternatively, the parent rules that the run record alone satisfies G4.

2. **LOW, scope.** `internal/gatecli/run.go:536`.
   - Summary: G1 asks that every doc text listing `beam.gate_host`'s values gain `farm-first`. The `execution.placeOn` comment still reads "auto, local or farm".
   - Evidence: `internal/gatecli/run.go:536`, "// placeOn is where the call's tier runs go: auto, local or farm." The tree-wide grep for the old three-value list matched only this file.
   - Fix: change it to "auto, local, farm or farm-first".

I made no tool calls and created no throwaway repository.
