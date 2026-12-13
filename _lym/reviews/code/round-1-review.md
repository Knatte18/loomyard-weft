---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/configreg/configreg.go:161
    summary: beam.triage_batch_min changes meaning from a wait before listing to a cap on a note's total wait, the wait for its run included, and no configreg Reinterpretation rewrites or flags a value a hub set, as PATTERN-config-layers requires; this hub's own Bolt beam.yaml sets triage_batch_min 15, which now releases a run's follow-up notes after 15 minutes
    fix: "Add a Reinterpretation to the beam module's Reinterpretations list in internal/configreg/configreg.go:161, with a new ID constant and rewrite function in internal/dobbyengine beside the existing per-task reinterpretations (ReinterpretPerTaskSettings and the others). The rewrite leaves a set beam.triage_batch_min in place and flags it with a way forward that names its new meaning, the cap on a note's total wait, the wait for its run included, and the command to raise it, such as `lym config beam --set triage_batch_min=240`. It covers the Bolt file, worktree files and board run_settings the way the existing per-task reinterpretations do. Then correct the Design decisions bullet in _lym/landing/summary.md that says no hub value needs a reinterpretation. Unverified: the exact flag signature the existing dobbyengine reinterpretations use; read one of them, such as ReinterpretAutonomyFull, before writing the new one."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/dobbytriage.go#filingRunInFlight
    summary: "The record says a run's note waits until the run lands, stops or is cancelled, but a halted run keeps its run status, so its notes wait for the beam.triage_batch_min cap; the docs say so outright, and README and role-triage.md drop \"stops\""
    fix: "In filingRunInFlight, also treat the filer as ended when its run status's state field is a halt state. The board writes such a state as `blocked · <producer>`, as boardengine's test row `RunStatus(\"blocked\", \"Code-Write\")` shows. Name the halt state words as one named constant set in boardengine next to IsRunStatus. Then reword docs/overview.md (the line beginning \"A run that halts keeps its run status\"), internal/dobbyengine/doc.go (the same line), README.md, contracts/orchrole/role-triage.md, internal/beamsetting/beamsetting.go and internal/dobbyengine/template.yaml to say a note waits until its run lands, halts or is cancelled. Add a row to TestHubIntakeDeps_ReadsTheBoard or the existing run-follow-up case, with the filer's status set to a halt status, reading FilingRunInFlight false. Unverified: the full set of state words batten writes for a halted or paused run; grep the writers of SetRunStatus for the state argument before naming the set."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/dobbyengine/triage.go#sweepCandidates
    summary: sweepCandidates ignores waitsForItsRun, so at full autonomy a covered note still waiting for its run is taken by a sweep line once it has waited beam.triage_wait_h, whenever triage_wait_h in minutes is below beam.triage_batch_min; this hub sets triage_wait_h 1, below the new 240 default cap
    fix: "In sweepCandidates (internal/dobbyengine/triage.go), skip a note for which note.waitsForItsRun(now) holds, in the case list beside `note.covered() && now.Sub(note.Created) < wait`, and add that to its doc comment. Add a row to the existing sweep test in internal/dobbyengine, with a FilingRunInFlight note past triage_wait_h and within its BatchMin, that no sweep line lists it."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/taskguard.go#stampFiledBy
    summary: stampFiledBy stamps the slug of a run of another hub that owns this board as a sandbox, a slug of another board, which filingRunInFlight can match to an unrelated local task of the same slug and hold the note while that task runs
    fix: "In stampFiledBy, stamp only when the strand name's shortname is this board's hub shortname, read from the Board the critical section runs on; a note from another hub's run carries no filed_by and follows the quiet period. Add a row to TestTaskCreationGuard with the sandbox owner run's strand and filedBy {\"finding\": \"\"}. Unverified: the field on Board that holds this hub's shortname; read Board's fields and the sandboxOwnerRun check in taskguard.go first."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/boardengine/rename.go#renameSlug
    summary: renameSlug rewrites depends_on, ahead_of, project and order but not other entries' filed_by, so renaming a run's task while it runs releases its follow-up notes at once
    fix: In renameSlug, also rewrite FiledBy on every entry whose FiledBy equals the old slug to the new slug, next to the depends_on rewrite.
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/beamcli/doc.go:23
    summary: The beamcli package doc still says a note carries its four triage settings; there are now five, and a note also carries whether its filing run is in flight
    fix: In internal/beamcli/doc.go:23, drop the count (say its triage settings) and add that the note carries whether the run that filed it is still in flight.
---

### [BLOCKING] beam.triage_batch_min changes meaning with no reinterpretation

**Location:** `internal/configreg/configreg.go:161`

**Issue:** The diff turns `beam.triage_batch_min` from the wait before a batch lists a note into the most a note waits, the wait for its run included, and documents the change that way in every doc it touches.
`PATTERN-config-layers`, Config reinterpretation, requires a binary that changes a hub config value's meaning to carry a `configreg.Reinterpretation` that rewrites the value to its old meaning or flags it with a way forward.
The change description argues no reinterpretation is needed because the key still sends a line once a note has waited it.
That holds for the line trigger, but the value now also bounds the run wait.
This hub's own `_bolt/_lym/config/beam.yaml:11` sets `triage_batch_min: 15`, so on this hub a run's follow-up notes go after 15 minutes, before almost any run ends, which defeats the change's main point.

### [MEDIUM] A halted run holds its notes until the cap

**Location:** `internal/beamcli/dobbytriage.go#filingRunInFlight`

**Issue:** The board entry's Idea names three ends that release a run's notes: the run lands, stops or is cancelled.
`filingRunInFlight` releases on `done` (landed) and `draft` (cancelled, `pairteardown/claim.go`), but a halted run keeps a run status such as `blocked · Code-Write`.
`docs/overview.md` and `internal/dobbyengine/doc.go` state that halted runs' notes wait for the cap, and `README.md` and `role-triage.md` drop "stops".
The board status tells a halted run apart from a running one, so the release the entry asks for can be built.

### [MEDIUM] The full-autonomy sweep takes a note that waits for its run

**Location:** `internal/dobbyengine/triage.go#sweepCandidates`

**Issue:** `postTriage` leaves a note out while `waitsForItsRun` holds, but `sweepCandidates` reads the same notes without that filter.
A covered note becomes a sweep candidate once it has waited `beam.triage_wait_h`.
When that wait is shorter than `beam.triage_batch_min`, the sweep line takes a run's follow-up note while it still waits for its run, and lists it for a draft task instead of the run's one triage line.
This hub sets `triage_wait_h: 1`, below the new default cap of 240 minutes.

### [LOW] filed_by can name a task of another board

**Location:** `internal/boardengine/taskguard.go#stampFiledBy`

**Issue:** `IsRunAgentSession` accepts a run of another hub that owns this board as a sandbox, and `stampFiledBy` stamps its slug without checking the shortname.
`filingRunInFlight` then looks that slug up on this board, where it may name an unrelated task, and holds the note while that task runs.

### [LOW] Renaming a running task releases its follow-up notes

**Location:** `internal/boardengine/rename.go#renameSlug`

**Issue:** A rename rewrites the references other entries hold to the slug, but not `filed_by`.
A run's notes then name a slug no task holds, so `filingRunInFlight` reads them as not in flight and they go on the next quiet period.

### [LOW] beamcli's package doc still counts four triage settings

**Location:** `internal/beamcli/doc.go:23`

**Issue:** The package doc says a note carries its four triage settings; `beam.triage_quiet_min` makes five, and `triageNotes` now also sets `FilingRunInFlight`.

## Rejected

- Rename re-stamps `filed_by` (code-affected-set, finding 2, first half): the write critical section runs `renameSlug` over `loaded` before `stampFiledBy` (`internal/boardengine/board.go:213-216`), so a renamed note's new slug is in `existed` and is not re-stamped.
- A beam project's own run never holds its notes (code-correctness, finding 3): beam projects carry run statuses for their lifetime rows, and the beam's own dobby, triage agent and answerer share its slug, so holding on the beam would hold every such note up to the cap; the `KindTask` check is the sound choice, and the doc comment names it.
- Halted runs as a separate `scope` finding (code-scope, finding 1): the same defect as F2, merged there.
