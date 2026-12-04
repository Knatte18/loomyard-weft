# Card 6 — triage-cadence-keys

**Create:**
- `plan:internal/beamsetting#TriageCadenceKey` -> `const TriageCadenceKey = "triage_cadence"`
- `plan:internal/beamsetting#TriageTypesKey` -> `const TriageTypesKey = "triage_types"`
- `plan:internal/beamsetting#TriageBatchMinKey` -> `const TriageBatchMinKey = "triage_batch_min"`
- `plan:internal/beamsetting#TriageBatchCountKey` -> `const TriageBatchCountKey = "triage_batch_count"`
- `plan:internal/beamsetting#TriageCadenceImmediate` -> `const TriageCadenceImmediate = "immediate"`
- `plan:internal/beamsetting#TriageCadenceBatch` -> `const TriageCadenceBatch = "batch"`
- `plan:internal/beamsetting#TriageCadenceOff` -> `const TriageCadenceOff = "off"`
- `plan:internal/beamsetting#TriageCadenceValues` -> `func TriageCadenceValues() []string`
- `plan:internal/dobbyengine#TriageSetting` -> `type TriageSetting struct`
- `plan:internal/dobbyengine#LookupTriage` -> `func LookupTriage(chain TaskSettingChain) (TriageSetting, error)`
- `plan:internal/dobbyengine#parseTriageTypes` -> `func parseTriageTypes(text string) []string`
- `plan:internal/dobbyengine#TestLookupTriage` -> `func TestLookupTriage(t *testing.T)`

**Edit:**
- `internal/beamsetting#TaskKeys`
- `internal/dobbyengine#ConfigSpec`
- `internal/dobbyengine#checkTaskSetting`
- `internal/dobbyengine#TriageWaitHKey`
- `internal/dobbyengine#Config`
- `internal/dobbyengine/template.yaml`
- `internal/dobbyengine/doc.go`
- `internal/dobbyengine#TestLookupTaskSettings`
- `internal/dobbyengine#TestLoadConfig`
- `internal/hubgeom#readBeamSettings`
- `internal/hubgeom#BoardSettingKeys`
- `internal/hubgeom/doc.go`
- `internal/hubgeom_test#TestBeamModes`
- `internal/hubgeom_test#TestBeamModes_AFailedReadCostsItsOwnValue`
- `internal/boardengine#BeamMode`
- `internal/boardengine#BeamMode.settings`
- `internal/boardengine#settingLabels`
- `internal/boardengine/doc.go`
- `internal/boardengine_test#TestRenderToDisk_ReadsTheInstalledBeamModes`
- `pattern/PATTERN-config-layers.md`
- `internal/landingshed#Finalize.configChangeNotice`
- `internal/landingshed/doc.go`
- `cmd/lym#fileLengthRatchet`

**Uses:**
- `internal/dobbyengine#lookupAsText`

**Intent:**
Add the four triage cadence keys as per-task beam settings (D6), read over a note's board chain through `dobbyengine`'s one per-task lookup.
Nothing reads them for triage yet; card 8 does.

- `internal/beamsetting` declares the four keys and beam.triage_cadence's values, and `TaskKeys` returns the four after its present keys, so `dobbyengine.TaskSettingKeys`, the hub default file's denial and `CheckLocalValues` take them up.
- `ConfigSpec` gives each `configengine.CategoryNone`, open to the local layer like the other per-task keys.
- `checkTaskSetting` takes:
  beam.triage_cadence, one of `TriageCadenceValues` (`immediate`, `batch`, `off`);
  beam.triage_types, a text of comma-separated labels, each non-empty once trimmed, answered as given;
  beam.triage_batch_min, a whole number of at least 1, answered as its decimal text;
  beam.triage_batch_count, a whole number of at least 0, answered the same way.
  A whole number is a YAML integer from a layer, or a `float64` with no fraction from a board entry's JSON `run_settings`, which `entryTaskSetting` passes through as JSON decodes it.
  Each refusal names the key, what it takes and today's way forward through `beamSetCommand`.
- `plan:internal/dobbyengine#LookupTriage` reads the four keys over the chain through `lookupTaskSetting`, a refused value refused naming its place, into `plan:internal/dobbyengine#TriageSetting` (cadence, types, batch minutes, batch count).
  `plan:internal/dobbyengine#parseTriageTypes` is the one helper that parses beam.triage_types: split on commas, trimmed, empty items dropped.
- `template.yaml` gains `triage_cadence: "batch"`, `triage_types: "bug"`, `triage_batch_min: 60` and `triage_batch_count: 10`, each per-task line saying what it decides and "decided like beam.pull_request".
  `triage_wait_h`'s comment and `TriageWaitHKey`'s and `Config.TriageWaitH`'s docs say each dobby reads its own worktree's value as the age at which it lists a covered note due, and the orch reads its own worktree's value; it stays worktree-wide.
  The hub's default beam.yaml takes none of the four, as `TaskKeys` denies it every per-task key.
- The board files' settings view shows each place's triage cadence and types beside its autonomy:
  `BeamMode` gains `TriageCadence` and `TriageTypes` setting values (fields), `BeamMode.settings` and `settingLabels` list them after the autonomy, `readBeamSettings` reads them over the chain, and `BoardSettingKeys` names both keys so a write to them re-renders the board.
  `TestBeamModes` and `TestRenderToDisk_ReadsTheInstalledBeamModes` take the two added cells.
- `pattern/PATTERN-config-layers.md`'s per-task settings rule names the four keys.
- `Finalize.configChangeNotice`'s `unnamedBeamKeys` gains the four keys beside beam.autonomy: the operator alone sets them at every level (D3's triage-key row), so the notice never asks the orch to re-apply a change of one.
  `internal/landingshed/finalize.go` is on the file-length ratchet at exactly its line count, so it does not grow; when it shrinks, its `fileLengthRatchet` entry drops to the file's new count in the same commit.
- `doc.go` of `internal/dobbyengine`, `internal/hubgeom` and `internal/boardengine` names the keys where it lists the per-task settings or the settings view.

Tests, tier0 unless named:
- `TestLookupTaskSettings` gains rows for each key read from a place and from the template, and for a refused value of each.
- `TestLoadConfig` gains rows refusing a cadence `sometimes`, a batch minutes of 0 and a batch count of -1.
  The template rows and an entry's `run_settings` overriding the cadence live there alone.
- `plan:internal/dobbyengine#TestLookupTriage` is one table test of what `LookupTriage` adds over the per-key lookup: `bug, enhancement,` parsed as two types, the four values filled into the struct, and an entry's `run_settings` holding `{"triage_batch_min":30}` as JSON decodes it, read as 30.
  These add under 1 second.
- `TestBeamModes` is tier1.
- `TestBeamModes_AFailedReadCostsItsOwnValue` (tier1) builds a whole `boardengine.BeamModes` want literal, so its root's and its beam's `BeamMode` gain the triage cadence and types cells as the chain reads them.

**ImpactSummary:** Four new per-task keys flow through the existing per-task lookup, local-value check and settings view; no existing key or reader changes behaviour.

**Commit:** 6: Add the triage cadence keys to beam.yaml's per-task settings
