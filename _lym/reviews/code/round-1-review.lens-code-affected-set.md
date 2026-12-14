```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find what reads or describes it outside the diff, and report what the diff leaves wrong.

**Per change, the set found and whether it is covered**

1. **`NoteView.FilingRunInFlight` split into `FiledByRun` / `FilerInFlight`, plus the new `Issues` field.** Users are `internal/beamcli/dobbytriage.go` (the wiring), `dobbyintake_integration_test.go`, `triageagent_test.go` and `intake_test.go`. All are updated, and no reference to the old name is left in Go, md or yaml. Covered.
2. **`waitsForItsRun` renamed to `waitsForItsFiler`.** Callers are `sweepCandidates` and `postTriage`, both updated, with no leftover reference. Covered.
3. **Under `immediate`, a run's note now waits (bounded by `beam.triage_batch_min`), and intake-filed notes wait for the agent's conclusion.** Descriptions of this behaviour:
   - Covered: `docs/overview.md`, `internal/dobbyengine/doc.go`, `template.yaml`, `internal/beamsetting/beamsetting.go`, `internal/beamcli/doc.go`.
   - Not covered: `contracts/orchrole/role-triage.md`, `README.md`, `internal/dobbyengine/triagesetting.go`.
   - Fine as they stand: `internal/heddleengine/glossary.md:46` (generic) and `internal/boardengine/doc.go:401` (filed_by stays the run's slug).
4. **`triageLineGoes` sends a line at once when a fresh note has `FiledByRun`.** It is described in `dobbyengine/doc.go` and `overview.md`, both updated. Covered.
5. **`triageStep` now reads the intake record through `markIntakeFiled`.** Every dobby's geometry already carries `IntakeRecord` (`hubgeom/dobbygeom.go:80`), and the `triageStep` doc is updated. Covered.
6. **Repository rule documents.** `PATTERN-config-layers` (Config reinterpretation) applies to the change in what `beam.triage_cadence: immediate` means, and `beam.triage_batch_min` now applies under `immediate`. Not covered: no reinterpretation ships (finding 1).
7. **Commit message (fa1b9cc3d).** It carries no `Pattern-Departure:` trailer, so nothing excuses the gap in item 6.
8. **Declared PATTERN changes.** The directive declares none. Nothing to check.

**Findings**

1. **BLOCKING · design · `internal/dobbyengine/triage.go:97` (`waitsForItsFiler`).**
   - The diff changes what the hub value `beam.triage_cadence: immediate` means: a run's or intake agent's note no longer goes at once but waits up to `beam.triage_batch_min`. It also widens `beam.triage_batch_min` to cover `immediate`.
   - No `configreg.Reinterpretation` ships, and no flag with a way forward either. `PATTERN-config-layers` requires one for a change in a hub config value's meaning (`pattern/PATTERN-config-layers.md`, Config reinterpretation rule).
   - The change description justifies skipping one only for `triage_batch_min` ("values keep their meaning, a count of minutes"). It says nothing about `immediate`, the value the hub is said to run.
   - The commit carries no `Pattern-Departure:` trailer.
   - Evidence: `pattern/PATTERN-config-layers.md` ("Changing a hub config value's meaning: a binary carries a `configreg.Reinterpretation`…"); `_lym/landing/summary.md`, Design decisions.
2. **MEDIUM · consistency · `contracts/orchrole/role-triage.md:9-16`.**
   - The orch's triage role file still says `immediate` "lists a covered note at once". It still limits the run wait to `batch` ("Under `batch`, a note a run's agent filed waits until that run lands…").
   - It still says `beam.triage_batch_min` applies "under `batch`" only, and never mentions that intake-agent notes wait for the conclusion.
   - The orch acts on this file, so it now describes behaviour the dobby no longer has.
   - Evidence: `contracts/orchrole/role-triage.md:9,12,15-16`.
3. **LOW · consistency · `README.md:88-90`.**
   - The README describes `beam.triage_batch_min` as the wait "before a batch lists it" only.
   - It says nothing of intake-agent notes waiting for the agent's conclusion, or of the filer's notes then going together at once.
   - Evidence: `README.md:85-90`.
4. **LOW · consistency · `internal/dobbyengine/triagesetting.go:24`.**
   - The `TriageSetting.BatchMin` field doc still reads "the most minutes a covered note waits before a batch lists it". `waitsForItsFiler` now also uses it to bound the filer wait under `immediate`.
   - Evidence: `internal/dobbyengine/triagesetting.go:24`, `internal/dobbyengine/triage.go:97-99`.

I created no throwaway repository.

**Tool calls**
1. Grep for leftovers of the old names and wording, and the list of files naming `triage_cadence`. My context had no search beyond the diff's own files.
2. Grep of the cadence wording in each file that names `triage_cadence`, to find descriptions the diff leaves alone. My context lacked them.
3. Read of `contracts/orchrole/role-triage.md`, `README.md:80-95`, `internal/boardengine/doc.go:398-406` and `internal/dobbyengine/triagesetting.go:15-30`, to confirm the stale lines. My context lacked these files.
