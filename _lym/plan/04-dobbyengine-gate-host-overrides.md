# Card 4 — dobbyengine lists the places whose own beam.gate_host overrides the prime's

**Create:**
- `plan:internal/dobbyengine#GateHostOverride` -> `type GateHostOverride struct`
- `plan:internal/dobbyengine#GateHostOverrides` -> `func GateHostOverrides(places []TaskSettingPlace) ([]GateHostOverride, error)`
- `plan:internal/dobbyengine#TestGateHostOverrides_ListsThePlacesThatSetTheirOwn` -> `func TestGateHostOverrides_ListsThePlacesThatSetTheirOwn(t *testing.T)`

**Extends:**
- `internal/dobbyengine/doc.go`
- `pattern/PATTERN-config-layers.md`

**Uses:**
- `internal/dobbyengine#fileTaskSetting`
- `internal/dobbyengine#lookupTaskSetting`

**Intent:**
The placement picker lists each beam or task whose own `beam.gate_host` overrides the prime's (D8), read through an export of `internal/dobbyengine`, which alone reads the per-task settings (`tasksetting.go`).

- `GateHostOverride` holds the place's `Name` (its slug) and the `Value` it sets.
- `GateHostOverrides(places)` returns, in the order given, each place that is not the prime's (its `Name` is not empty) and whose own layer sets `beam.gate_host`:
  for a board entry's place, its worktree's own files and then the entry's `RunSettings`; for a beam's place, its worktree's own files, read as `lookupTaskSetting` reads one place.
  A place marked `Absent`, or with no `Anchor` and no entry values, sets nothing.
  A value the key does not take is refused with the same error the lookup gives, naming the place.
- The caller hands the head place of each chain it built (card 9 builds one chain per local beam and per board task through `hubgeom.TaskSettingChain`).
  The export reads one place each and never walks up a chain, so an override is a place's own value.
- `pattern/PATTERN-config-layers.md`'s background lists `GateHostOverrides` beside `OwnSettingDirs` and `hubgeom.BeamModes` among the readers of one place's own per-task value.

Test: `TestGateHostOverrides_ListsThePlacesThatSetTheirOwn` (tier0), in the style of `TestLookupTaskSettings_BoardEntryPlaces`, builds four places in temp dirs: a beam whose `beam.yaml` sets `farm-first`, a task whose `run_settings` sets `local`, a task that sets nothing and the prime that sets `farm`.
It wants the beam and the first task with their values, and a refusal naming the place for a value the key does not take.
It adds about 0.05 seconds to one tier0 run.

**ImpactSummary:** One new export and type in dobbyengine's per-task reader; no existing lookup changes.

**Commit:** 4: dobbyengine: list the places whose own gate host overrides the prime's
