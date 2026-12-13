---
verdict: BLOCKING
prior:
  - id: F1
    status: open
    answer: The fix covers the hub's Bolt beam.yaml and each worktree's own and local files, but a beam.triage_batch_min set in a board entry's run_settings on a note's chain, a note's own entry or its plain project's, is still neither rewritten nor flagged, as FlagTriageBatchCap's doc comment says outright. PATTERN-config-layers asks that a value the hub chose keeps its meaning or is flagged, so the run_settings half stays open. Carried as F1.
  - id: F2
    status: resolved
    answer: filingRunInFlight now releases a note whose filer's status state reads halted or paused, the integration test pins a halted and a paused filer, and every doc the finding named now says lands, halts, pauses or is cancelled. How the state is read is a separate defect, raised as F2 of this round.
  - id: F3
    status: resolved
    answer: sweepCandidates skips a note for which waitsForItsRun holds, its doc comment says so, and the sweep row in TestTriageAgent adds a FilingRunInFlight note past beam.triage_wait_h and within its BatchMin that the sweep listing leaves out.
  - id: F4
    status: resolved
    answer: stampFiledBy stamps only when the strand name's shortname is Board.hubShortname, boardcli and retrocli fill Config.HubShortname from the hub's Bolt shortname record, and TestTaskCreationGuard pins that a run of another hub's note carries no filed_by.
  - id: F5
    status: withdrawn
    answer: Accepted. Store.Rename refuses an entry holding a run status before renameSlug runs (internal/boardengine/rename.go:65), and filingRunInFlight holds a note only while the filer holds a run status, so no rename can release a note that is waiting.
  - id: F6
    status: resolved
    answer: internal/beamcli/doc.go now says the notes carry their triage settings with no count, and that each says whether the run that filed it is still in flight.
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: design
    location: internal/dobbyengine/reinterpret.go#FlagTriageBatchCap
    summary: "beam.triage_batch_min changed meaning to a cap on a note's whole wait, its run's included, and the beam-triage-batch-cap reinterpretation flags a short value only in the hub's and worktrees' beam.yaml files; a value set in a board entry's run_settings on a note's chain (the note's own entry or its plain project's) is neither kept in its old meaning nor flagged, as PATTERN-config-layers requires"
    fix: "Choose one of two. (a) Build the board half: add a step to internal/hubreconcile/walk.go that runs once per hub behind the beam-triage-batch-cap marker, not on every walk as carryMovedRunSettings does, reads every board entry's run_settings through boardengine.RewriteEntrySettings or a read-only twin, and mails the prime orch one flag line per entry whose beam triage_batch_min is below 240, naming the entry's slug, the value, the meaning dobbyengine's triageBatchCapMeaning states, and the way forward `lym board upsert` with the raised value; put the per-entry judgment in internal/dobbyengine beside FlagTriageBatchCap, reusing belowTriageBatchCapDefault, and give TestFlagTriageBatchCap or the walk's own test one row for an entry's run_settings. Then drop the sentence `The board's run_settings are not read.` from FlagTriageBatchCap's doc comment and name the board in the Design decisions bullet of _lym/landing/summary.md. (b) Accept the gap: leave the code, and have the run's parent record a ruling that keeps run_settings out of this reinterpretation. Unverified: whether hubreconcile's walk already holds a marker-gated hook for a reinterpretation that reads the board; only carryMovedRunSettings, which runs on every walk with no marker, was read."
  - id: F2
    severity: BLOCKING
    class: design
    location: internal/beamcli/dobbytriage.go#filingRunInFlight
    summary: "filingRunInFlight decides whether the filing run has stopped from the state half of the filer's board status, through the new boardengine.RunStatusState, and the diff rewrites runlock.go's rule that the state half is display only; PATTERN-run-fsm allows a run's lifecycle state to be read only through runfsm over the inputs pairteardown.ReadRun reads, and the board's display state can disagree with runfsm.Derive, for example a pause intent on the batten record, which Derive reads as Paused and whose writer in internal/shedrun/intents.go writes no board status"
    fix: "Choose one of two. (a) Read the state through runfsm: in internal/beamcli/dobbytriage.go, have triageNotes collect the distinct FiledBy slugs that name a task holding a run status, call pairteardown.ReadRun(prime, slug) once for each, already imported elsewhere in package beamcli, and take runfsm.Derive(records).State; filingRunInFlight then reads a filer as in flight when that state is none of runfsm.Landed, runfsm.Cancelled, runfsm.Halted, runfsm.Paused and runfsm.NoRun, and as not in flight when ReadRun fails, logged once per episode through chainReads' kind of logger.EpisodeSet. Remove boardengine.RunStatusState from internal/boardengine/runlock.go and restore RunStatus's doc comment line `The state half is display only; every decision reads the producer half.` Keep the halted, paused and running rows of TestHubIntakeDeps_ReadsTheBoard, building each state through the run records ReadRun reads rather than through SetRunStatus. (b) Keep the board read: leave the code, and have the run's parent rule that the triage's read of the board's display state is outside PATTERN-run-fsm, or amend that entry. Unverified: what ReadRun costs per call on a machine where the filer's pair does not stand, which reads origin's fetched records; its body past internal/pairteardown/runread.go:81 was not read."
---

### [BLOCKING] A run_settings beam.triage_batch_min is still neither kept nor flagged

**Location:** `internal/dobbyengine/reinterpret.go#FlagTriageBatchCap`

**Issue:** Round 1's fix added `beam-triage-batch-cap`, which flags a value below 240 in the hub's beam.yaml and in each worktree's own and local files.
The fixer's reason for leaving out board `run_settings` holds for the seam: `configreg.Reinterpretation.Rewrite` receives the hub file's bytes and the worktrees, and no board.
The board step that exists, `carryMovedRunSettings` in `internal/hubreconcile/walk.go`, runs on every walk with no marker, so a flag there would repeat on every walk.
The pattern's requirement does not depend on the seam, though.
A note or a plain project reads its own entry's `run_settings` (PATTERN-config-layers, Per-task beam settings), so a `triage_batch_min: 30` there now releases a run's follow-up notes after 30 minutes, the effect the flag warns of in the files, with no warning.
Leaving out a value set at or above the template's 240 is sound: such a value lets a run's notes wait at least as long as the default does, and the earlier line the quiet period sends comes from a new key's default, not from a change to this key's meaning.

### [BLOCKING] Whether the filing run has stopped is read from the board's display state

**Location:** `internal/beamcli/dobbytriage.go#filingRunInFlight`

**Issue:** The round 1 fix for halted runs added `boardengine.RunStatusState` and compares its result with `runfsm.Halted` and `runfsm.Paused`.
To license that, it changed `RunStatus`'s doc comment from "The state half is display only; every decision reads the producer half." to "The producer half decides what a run holds; the state half says how the run stands."
PATTERN-run-fsm's rule is "Reading or acting on a run's lifecycle state: only `internal/runfsm`'s states and act rule, over the inputs `pairteardown.ReadRun` reads."
The board status is not those inputs.
Its state half is written only at status-commit transitions: by batten's seam for rows before Run-Shed, and by loom's seam with `runfsm.TransitionState`.
`runfsm.Derive` reads Paused from a batten pause intent alone (`internal/runfsm/state.go:89`), and `shedrun`'s intent writer (`internal/shedrun/intents.go:71`) writes no board status, since `SetRunStatus` is called only from the batten and loom seams.
So a run paused by intent still reads as running on the board, and its notes wait out the cap, while the docs this diff changed say a note is released once its run pauses.
Which states release a note is right: landed sets the entry done through loom's Finish, a finished cancel clears the claim, and halted and paused are released.
How those states are read is the defect.

## Focus notes

- Release of a run's notes: landed (board `done`), cancelled (claim cleared by `clearRunClaim`), halted and paused release a note, and starting, running and landing hold it.
  Code, `docs/overview.md`, `internal/dobbyengine/doc.go`, README.md, `contracts/orchrole/role-triage.md`, `internal/beamsetting/beamsetting.go` and `internal/dobbyengine/template.yaml` agree on that set, and so does the entry's Idea ("lands, stops or is cancelled").
  The defect is in the read, raised as F2.
- Readers of triage notes: `postTriage` drops a waiting note before it is listed, fresh or due, and `sweepCandidates` skips it.
  `recordedTick` and `advanceTriage` list nothing; they record a waiting note as covered, so it is not held once its run ends.
  Every reader that can list or take a note treats a waiting note the same way.
- `filed_by`: `stampFiledBy` stamps only a note a write adds from a run session whose shortname is the board's hub's.
  A sandbox owner's run, cwd'd in the sandbox hub, carries another shortname and stamps nothing.
  A rename cannot reach a filer while its run holds the entry.
- The change description's account of the reinterpretation (flags each hub and worktree `beam.yaml` below the new default, keeps the value) matches the code.
