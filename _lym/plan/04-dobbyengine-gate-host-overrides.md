# Card 4 — dobbyengine lists the places whose own beam.gate_host overrides the prime's

**Create:**
- `plan:internal/dobbyengine#GateHostOverride` -> `type GateHostOverride struct`
- `plan:internal/dobbyengine#GateHostOverrides` -> `func GateHostOverrides(places []TaskSettingPlace) ([]GateHostOverride, error)`
- `plan:internal/dobbyengine#TestGateHostOverrides_ListsThePlacesThatSetTheirOwn` -> `func TestGateHostOverrides_ListsThePlacesThatSetTheirOwn(t *testing.T)`

**Edit:**
- `internal/dobbyengine/doc.go`

**Extends:**
- `pattern/PATTERN-config-layers.md`

**Uses:**
- `internal/dobbyengine#fileTaskSetting`
- `internal/dobbyengine#lookupTaskSetting`

**Intent:**
The placement picker lists each beam or task whose own `beam.gate_host` overrides the prime's (D8), read through an export of `internal/dobbyengine`, which alone reads the per-task settings (`tasksetting.go`).

- `GateHostOverride` holds the place's `Name` (its slug) and the `Value` it sets.
- `GateHostOverrides(places)` returns, in the order given, each place whose own layer sets `beam.gate_host`:
  for a board entry's place, its worktree's own files and then the entry's `RunSettings`; for a beam's place, its worktree's own files, read as `lookupTaskSetting` reads one place.
  A place with no `Anchor` and no entry values sets nothing.
  A value the key does not take is refused with the same error the lookup gives, naming the place.
- The caller hands the head places of local beams and board tasks only, so never the prime's place or an absent beam's (card 9 builds one chain per local beam and per board task through `hubgeom.TaskSettingChain`).
  The export reads one place each and never walks up a chain, so an override is a place's own value.
- `internal/dobbyengine/doc.go`'s sentence that the per-task settings are read only through the lookups it lists names `GateHostOverrides` as the reader of one place's own `beam.gate_host`.
- `pattern/PATTERN-config-layers.md`'s background lists `GateHostOverrides` beside `OwnSettingDirs` and `hubgeom.BeamModes` among the readers of one place's own per-task value.

Test: `TestGateHostOverrides_ListsThePlacesThatSetTheirOwn` (tier0), in the style of `TestLookupTaskSettings_BoardEntryPlaces`, builds three places in temp dirs: a beam whose `beam.yaml` sets `farm-first`, a task whose `run_settings` sets `local` and a task that sets nothing.
It wants the beam and the first task with their values, and a refusal naming the place for a value the key does not take.
It adds about 0.05 seconds to one tier0 run.

**ImpactSummary:** One new export and type in dobbyengine's per-task reader; no existing lookup changes.

**Commit:** 4: dobbyengine: list the places whose own gate host overrides the prime's
