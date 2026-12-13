```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to a goal point of the board entry and checked that every goal point is built.

**Decisions.** The decision record alone is the answer key. It has no `Added after Discussion` entries, so the decisions are the four Idea bullets under `## Goal`:
- G1: a line goes after a quiet period, with a new key such as `beam.triage_quiet_min` (default 5). `beam.triage_batch_count` still sends a line at once.
- G2: a note filed by a run in flight waits until that run lands, stops or is cancelled. The run's quiet period does not apply to it.
- G3: a note filed outside any run follows the quiet period alone.
- G4: `beam.triage_batch_min` is removed or becomes a cap. The run picks one and writes it in the docs.

**Per change:**
- C1, the quiet-period key and its trigger: `beamsetting.TriageQuietMinKey`, `TriageSetting.QuietMin`, `LookupTriage`, `checkTriageValue`, `triageTakes`, the `ConfigSpec` category, the `template.yaml` line, and the `batch`/`quiet` logic in `triageLineGoes`. Traces to G1.
- C2, settlement-table and allowlist plumbing for the new key: `stopclass` `KeyTriageQuietMin` and the two rows, `hubgeom/autonomytable.go`, `landingshed/finalize.go` `unnamedBeamKeys`, the `docs/overview.md` table rows, and the `PATTERN-config-layers.md` rule. Forced by C1.
- C3, the `filed_by` stamp: `Task.FiledBy`, `stampFiledBy` in the write critical section, the store, replay and doc comments, and the `TestTaskCreationGuard` rows. Forced by C4, since nothing else can identify a run's notes.
- C4, a run's notes waiting for the run: `filingRunInFlight` in beamcli, `NoteView.FilingRunInFlight`, `waitsForItsRun`, and the `postTriage` exclusion. Traces to G2.
- C5, operator and orch notes carrying no `filed_by` and so following the quiet period alone. Falls out of C3 and C4. Traces to G3.
- C6, `beam.triage_batch_min` becoming a cap with its default raised from 60 to 240, written up in README, `role-triage.md`, `overview.md`, `template.yaml` and the comments. Traces to G4. The default raise is not asked for in so many words, but G4 leaves the cap's form to the run, and the commit message gives a reason (a cap that fits a run's length).
- C7, the `store.go` doc-comment merge in commit b634bb98. Forced by the file-length ratchet (`PATTERN-file-length`) after C3's comment line.
- C8, test updates: `intake_test.go` with its new subtests, `tasksetting_test.go`, `triagesetting_test.go`, and `dobbyintake_integration_test.go`. Forced by C1, C4 and C6.

**Per decision:**
- G1: built by C1 and C2. `batch_count` is untouched and still sends a line at once.
- G2: partly built by C4 and C3. Release on land (status `done`) and on cancel (status `draft`) is built. Release when the run stops is not (see Finding 1).
- G3: built by C5.
- G4: built by C6.

**Findings**

1. MEDIUM, class `scope`. Location: `internal/beamcli/dobbytriage.go:80-86` (`filingRunInFlight`).
   - Summary: G2 says a run's notes wait until the run "lands, stops or is cancelled", but nothing releases them when a run stops. A halted run keeps its run status, so its notes wait for the `beam.triage_batch_min` cap (240 minutes by default).
   - The diff states this as intended instead of building it:
     - `docs/overview.md` (diff 003, line 23): "A run that halts keeps its run status, so its notes wait for that bound."
     - `internal/dobbyengine/doc.go` (diff 007, line 58): "A run that halts keeps its run status, so its notes wait for that cap."
   - README (diff 001, line 17) and `contracts/orchrole/role-triage.md` (diff 002, line 20) say only "lands or is cancelled".
   - `runfsm/state.go` defines `Halted` and `Paused` as their own run states, apart from `Landed` and `Cancelled`.
   - The gap is a design decision the record does not license, so it is a scope gap against G2.

I found no other unrequested scope: every change either traces to a goal point or is forced by one that does.

I made no tool calls and created no throwaway repositories.
