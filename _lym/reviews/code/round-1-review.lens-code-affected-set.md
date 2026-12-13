```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find what reads, calls, asserts or describes it, and report any member the diff leaves wrong.

**Affected set per change**
- **New key `beam.triage_quiet_min`.**
  - Covered: `beamsetting` constants, `TaskKeys` and package doc; `dobbyengine` `ConfigSpec`, the check docs, `template.yaml`, `triagesetting.go` (lookup, takes, minimum) and `doc.go`; `stopclass` keys and both action rows; `hubgeom.AutonomyTableKeys`; the settlement table in `docs/overview.md`; the `landingshed` `unnamedBeamKeys` list; `PATTERN-config-layers.md`'s per-task rule; `README.md`; `role-triage.md`.
  - `hubgeom.BoardSettingKeys` lists none of the batch keys, so leaving this one out matches the other batch keys and needs no change.
  - Not covered: `internal/beamcli/doc.go:23` still says "its four triage settings".
- **`beam.triage_batch_min` changes from a wait to a cap, default 60 → 240.**
  - Every prose mention found by grep is updated: README, role-triage, overview, beamsetting, triagesetting, template, triage.go, dobbyengine doc, stopclass comment.
  - Not covered: the hub's own Bolt `_lym/config/beam.yaml:11` sets `triage_batch_min: 15`. The diff ships no `configreg.Reinterpretation` and no flag for it. On this hub the new run-wait is cut off after 15 minutes, which defeats the feature.
- **New `Task.FiledBy` / `filed_by` field.**
  - Covered: upsert refusal (it is absent from `UpsertPayloadKeys`, `store.go:438`); the replay table doc (`replay.go:196`); the doc comments in `boardengine/doc.go` and `task.go`.
  - Not covered: the rename path. `Rename` goes through `boardCriticalSection`, and `stampFiledBy` treats any slug that `loaded` lacks as an added note. So a run agent renaming an existing note re-stamps it.
  - `renameSlug` rewrites `depends_on`, `ahead_of`, `project` and `order`, but not other entries' `filed_by`.
- **New `NoteView.FilingRunInFlight` / `waitsForItsRun`.**
  - Covered: `triageNotes` sets it; `postTriage` reads it; the dobbyengine doc and the integration test cover it.
  - `sweepCandidates` does not read it. It is shielded by `triage_wait_h` (24 h) being larger than the cap (240 min) by default, so this is outside my lens.
- **Commit messages.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none needed. The test changes rename and replace `BatchWaitsItsMinutes`, and the new cases still pin a line going at the cap.

**Findings**

1. **BLOCKING, design.** Location: `internal/dobbyengine/triagesetting.go` (the key's meaning change), with no entry in `internal/configreg/configreg.go:161`.
   - Summary: `beam.triage_batch_min` changes meaning from a wait to a cap on a note's total wait, the run-wait included. No `configreg.Reinterpretation` rewrites the old value or flags it, which `PATTERN-config-layers` requires for a meaning change.
   - Effect: this hub's own `triage_batch_min: 15` now releases a run's follow-up notes after 15 minutes, so they no longer wait for the run.
   - The summary's claim that "no hub value needs a reinterpretation" does not hold for such a value.
   - Evidence: `pattern/PATTERN-config-layers.md:203`; `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/config/beam.yaml:11`; `_lym/landing/summary.md`, Design decisions.
2. **MEDIUM, design.** Location: `internal/boardengine/taskguard.go`, `stampFiledBy`.
   - Summary: `Rename` runs inside the same board critical section. A note renamed from a run agent's session has a slug that `loaded` lacks, so `stampFiledBy` overwrites its `filed_by` with the renaming run's slug. That contradicts the doc claim "Only the write that adds the note stamps it, and no write changes it".
   - Also, `renameSlug` does not rewrite other entries' `filed_by` when a run's task is renamed.
   - Evidence: `internal/boardengine/rename.go:40-44`, `rename.go:104-125`; `taskguard.go` (diff lines 99-113); `task.go` doc (diff lines 74-78).
3. **LOW, consistency.** Location: `internal/beamcli/doc.go:23`.
   - Summary: the package doc still says each note carries "its four triage settings". There are now five, and notes also carry `FilingRunInFlight`.
   - Evidence: `internal/beamcli/doc.go:23`.

I created no throwaway repositories.

Tool calls:
1. Grep for triage key lists and "four triage" outside the diff, to find stale key enumerations the manifest lacked.
2. Grep for docs listing output-only board fields, to check whether a field list needed `filed_by`.
3. Read `beamcli/doc.go` lines 20-30, `hubgeom/beammodes.go` `BoardSettingKeys`, the `rename.go` rename path, and the Bolt `beam.yaml` triage keys, to settle the stale doc, the key list, the rename write path and the hub's set value.
