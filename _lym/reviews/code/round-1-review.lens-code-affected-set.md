```yaml
lens: code-affected-set
outcome: reported
```

Task: review `ebf2973cc..HEAD` under the lens code-affected-set, covering what the diff's changes force outside the lines it touches.

**Affected sets, per change**

1. **New built-in entry type `dossier`** (`IsDossier`, `MakeDossier`, `checkDossierLabel`, reserved label, `withBuiltInType`): covered.
   - Set: board config and its validation, run-status writer, recurrence, runlock exemption, views, `viewcli/records.go`, dobby, autonomy, beamcli, battencli, entry-types spec, triage, tidy and notice stencils, orch-role, glossaries, overview.
   - The type refusal for hubs whose `board.yaml` has a clashing type is stated in the change description and tested.
2. **A run can end with its entry a note other than a Sketch, and the orch gets a dossier line**: not fully covered, see finding 1.
   - Covered: `landnotice.go`, dobbyengine and autonomy docs, orch-role, the overview's landing lines.
   - Not covered: the comments on `beam.land_notice` and `beam.orch_wake_batched`.
3. **darn recipe rows** (`Dossier-File` added, `PR-Review` and `Finalize` gated on `darn.dossier`): covered.
   - Set: engine registry, seams, conformance, envkit, interrupt policy, timing phases, checklist and entry-number tests, README, overview, recipe header, `pattern/PATTERN-shed-recipe-registry.md`. Its text on PR-Review's `off` stays true, since the new condition is an entry gate.
4. **`Finalize` can stand in a darn history as skipped**: covered, no defect found.
   - Readers that require Done: `battencli/land.go`, `pairteardown/claim.go`, `cancel.go`, `reportengine/landed.go`.
   - Readers that accept any entry: `reportengine/runs.go` `readLoomRecords` counts a dossier run as a full run, which matches its doc. `FinalizeEnteredByPair` treats the run as past its landing, so replay keeps this machine's commits for it, which is right for a run finished here.
   - Cost counts a run as landed by its landed-size record, not by this entry.
5. **Second output file of the darn writer** (`DarnInputs.DossierPath`, `darn-fragment-dossier`): not fully covered, see finding 2.
   - Covered: input wiring, preflight table build, archiving of stale outputs, marker tests.
   - Not covered: the stop steps in the write template and the measurements fragment.
6. **A darn run with an empty diff by design**: not fully covered, see finding 3.
   - Covered: landing, teardown and claim.
   - Not covered: the red-first gate on a `bug` entry.
7. **Config key `darn.dossier` and profile `groundwork`**: covered.
   - Set: template, `configreg` key list, profile lists in tests and docs, `benchPairProfiles`, `fabriccli/doc.go`, entry-types spec. The comments at `roleguard.go:232` and `:345` are finding 4.
8. **Move of `startRunPusher`, and the ratchet**: covered. The commit carries its `Loosened-Check:` line.
9. **Rubric items**
   - Declared PATTERN changes: none declared.
   - Commit messages: nothing missing.

**Findings**

1. **LOW, consistency.** `internal/dobbyengine/template.yaml:8` and `:22`, `internal/dobbyengine/config.go:34`, `internal/beamsetting/beamsetting.go:20`
   - Summary: the setting comments list which lines go whatever `beam.land_notice` reads, or always wake the orch, and omit the dossier line.
   - Evidence: `template.yaml:8` names only "a landed motif run's line" and a landing that changed no file. `:22` ends its list with "a motif run's Sketch line always wake the orch". The two Go comments repeat the first pair. `internal/dobbyengine/landnotice.go:4` says the line also goes for "a run that ended as a dossier", and `docs/overview.md:2996` groups that line with the Sketch line. An operator reading `beam.yaml` gets the old rule.

2. **LOW, consistency.** `contracts/stencils/darn/darn-template-write.md:69` and `:73`, `contracts/stencils/darn/darn-fragment-measurements.md:30`
   - Summary: the stop steps call the change description "your one output file", which is false on a groundwork run.
   - Evidence: all three lines carry that phrase. `darn-fragment-dossier.md` in the same prompt says every stop writes both files. The writer gets two contradicting instructions at a stop. I did not trace what the row does when the dossier file is missing.

3. **LOW, design.** `internal/loomshed/redfirstgate.go`, `internal/gateslot/redfirst.go` (`ProseOnly`)
   - Summary: a `bug` entry run with profile `groundwork` is held by the red-first gate, though its diff is empty by design.
   - Evidence: `ProseOnly` returns false for an empty diff ("An empty diff changes nothing and is not prose-only"), so the gate looks for a red-first test, finds none and holds the handoff until the parent records a reason. A `research` run on the same entry passes as prose-only. This is from reading the code, not from a run.

4. **NIT, consistency.** `internal/fabriccli/roleguard.go:232` and `:345`
   - Summary: two comments still say "a research or driver run", while the guard now admits groundwork.
   - Evidence: `benchPairProfiles` at `:169` lists `GroundworkProfile`, and `internal/fabriccli/doc.go:155` was updated to name all three.

**Tool calls (6 of 6)**

1. `template.yaml` lines 1-30 and a grep for `land_notice`: the context held the comment only truncated.
2. Grep for profile lists and bench pair text: to find leftover "research or driver" wording.
3. Grep for PR-Review gating text and "motif run": to find prose that lists the note-ending runs.
4. `reportengine/doc.go` and a grep for Finalize: to see what the reports document as a full run.
5. `beamsetting.go`, `config.go`, `endedrun.go`, `replay.go`, `runs.go`, `cost.go` spans: to trace a skipped Finalize and confirm the comments.
6. Callers of `FinalizeEnteredByPair`, part of the diff, and a grep for "one output file": to confirm the reach and exact lines.

No throwaway repository was created, no file was changed, and no test or build was run.
