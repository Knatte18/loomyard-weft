---
verdict: APPROVED
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: design
    location: internal/beamcli/dobbytriage.go#filingRunsInFlight
    summary: "The arbiter's ruling arbiter-r1-06091a chose option (b): only a filer task whose run profile is driver sets FiledByRun and FilerInFlight. The diff still marks every run's agent: filingRunsInFlight keys any filer slug that names a task, and triageNotes sets FiledByRun and FilerInFlight from that map, so under immediate an ordinary run's note still waits for its run, up to beam.triage_batch_min. The texts the ruling names still say every run's note waits."
    fix: "In internal/beamcli/dobbytriage.go#filingRunsInFlight, key a filer only when its run profile is runprofile.DriverProfile (internal/runprofile/runprofile.go:61). Read the profile from the filer's board entry, boardengine.Task.Profile (internal/boardengine/task.go:58), and when that is empty from the recipe's default profile through runprofile.Load(...).Default(recipe) (internal/runprofile/runprofile.go:193,209), or from the run's own usage record; leave a non-driver filer out of the map so triageNotes leaves FiledByRun and FilerInFlight false for its notes. Update the triageNotes and filingRunsInFlight doc comments to match. In internal/beamcli/dobbyintake_integration_test.go#TestHubIntakeDeps_ReadsTheBoard, give the filer tasks of run-followup and remote-followup (and halted, paused, landed) the driver profile where they should wait, and add one non-driver in-flight filer whose note carries FiledByRun false and FilerInFlight false. Reword the run-wait sentences to say only a driver run's notes wait, in docs/overview.md (beam.triage_* section, the board-stamp paragraph), README.md (the triage settings paragraph), contracts/orchrole/role-triage.md (the paragraph after the setting bullets), internal/dobbyengine/doc.go (the filer-wait bullet and the triageLineGoes bullet), internal/dobbyengine/triage.go (FiledByRun's doc, waitsForItsFiler's doc and triageLineGoes's doc), internal/dobbyengine/template.yaml (triage_cadence, triage_quiet_min, triage_batch_min comments), internal/beamsetting/beamsetting.go (the cadence values' group comment), and the flag text triageFilerWaitMeaning in internal/dobbyengine/reinterpret.go. Unverified: which of the three profile sources the dobby's process can read cheaply each tick; the runprofile.Load call needs the board's configengine.Dirs, which hubTriageDeps would have to pass to triageNotes, and its wiring was not read."
prior:
  - id: F1
    status: resolved
    answer: "FlagTriageFilerWait, FlagTriageFilerWaitEntries and FlagProfileTriageFilerWait in internal/dobbyengine/reinterpret.go flag the hub beam.yaml, each worktree's own files, open notes' and plain projects' run_settings, and run profile blocks that set immediate, each with a way forward. Both are registered in internal/configreg/configreg.go, and the summary no longer claims no reinterpretation ships."
  - id: F2
    status: open
    answer: "Ruled in scope by the arbiter (option b, driver runs only); the code still holds every run's notes. Carried as F1 with class design."
  - id: F3
    status: resolved
    answer: "Commit 66132db4 carries a Root-Cause trailer naming outsider_text, and the summary's section on the reported wait says so. internal/boardengine/intakeguard.go:103-109 marks every note an intake write adds as outsider_text whenever its listing holds an untrusted issue, which makes the trailer's cause plausible; the note itself is no longer on the board, so the cause stays unverified."
  - id: F4
    status: resolved
    answer: "triageStep now passes markIntakeFiled's error to stepFailed with the new d.intakeMarkReads episode and goes on; AnUnreadableIntakeRecordStillListsNotes pins that a line still posts."
  - id: F5
    status: resolved
    answer: "contracts/orchrole/role-triage.md now describes the filer wait under every cadence but off and the intake agent's wait; its driver-only narrowing is part of carried F2."
  - id: F6
    status: resolved
    answer: "The Merge danger section now reads one-way, blast radius dobby."
  - id: F7
    status: resolved
    answer: "A slug naming no task and an unread run are now left out of the map, so FiledByRun stays false for them; the landed-task row and the beam-filed row in TestHubIntakeDeps_ReadsTheBoard pin both. Keeping FiledByRun for a done task's note is accepted: without it the run's notes would wait out the quiet period once it lands."
  - id: F8
    status: resolved
    answer: "Accepted: judgeIntakeAdd in internal/boardengine/intakeguard.go refuses a project on an intake note, so only the prime's dobby holds intake notes, and triageStep marks them only there."
  - id: F9
    status: resolved
    answer: "TriageSetting.BatchMin's doc and README.md now say beam.triage_batch_min bounds the filer wait and that a filer's notes then go together."
---

### [MEDIUM] Every run's notes still wait, though the arbiter ruled that only a driver run's do

**Location:** internal/beamcli/dobbytriage.go#filingRunsInFlight

**Issue:** The ruling `arbiter-r1-06091a` settles round 1's F2 on option (b).
Under `immediate`, an ordinary run's note goes to triage at once, and only a filer task whose run profile is `driver` sets `FiledByRun` and `FilerInFlight`.
`filingRunsInFlight` still enters every filer slug that names a task.
`triageNotes` sets `FiledByRun` and `FilerInFlight` from that entry, so under `immediate` any run's note still waits until its run ends or `beam.triage_batch_min` passes, which defaults to 240 minutes.
The texts the ruling names to update still say every run's note waits.
These are `docs/overview.md`, `README.md`, `contracts/orchrole/role-triage.md` and the `beam-triage-filer-wait` flag text in `triageFilerWaitMeaning`.
The carry rules keep this finding at its prior severity, MEDIUM, with its class moved off `decision` because the parent ruled it in scope.

## Focus answers

- Config meaning change: `TriageFilerWaitReinterpretationID` and `ProfileTriageFilerWaitReinterpretationID` are registered in `internal/configreg/configreg.go`, on the beam module with `RunsWithoutFile` and `FlagEntries`, and on the profiles module.
  They reach the hub `beam.yaml`, each told worktree's own files through `ownTaskSetting`, the `run_settings` of open notes and plain projects (the entries a note's chain reads), and profile blocks.
  Each line names a way forward.
  This meets PATTERN-config-layers' reinterpretation rule.
  The summary's Merge danger lines, one-way and dobby, and its sentence that a reinterpretation flags each place setting `immediate`, match what ships.
  Once carried F1 lands, the flag text must change with it.
- The reported wait: commit `66132db4` names `outsider_text` in a `Root-Cause:` trailer, and the summary leaves that rule unchanged.
  `intakeguard.go` marks every note an intake write adds as outsider text when the listing holds an untrusted issue, so the cause is plausible.
  The note is gone from the board, so I could not confirm it.
  The prime log shows that 09:37:47Z is a heartbeat and not a triage line.
  No triage line follows the 08:58:24Z conclusion until the sweep line at 10:44:56Z, which fits a note triage never covers.
- Failure path: when `markIntakeFiled` fails, `triageStep` logs it once per episode through `d.intakeMarkReads` and goes on with no note marked.
  Only the prime's dobby makes the read, so beams' dobbies are untouched.
  The line, the sweep and the tick record all proceed.
  The intake agent's notes then follow their cadence, so under `immediate` they go one by one during the outage; that is the accepted degradation.
- Which notes wait: a filed_by naming a beam, and a run whose records do not read, are left out of the map, so `FiledByRun` is false and the note follows its cadence.
  A done task's note carries `FiledByRun` and so goes at once when fresh.
  Intake notes are held only in the prime's dobby, which is the dobby whose state gets `LineOwed`.
- Text agreement: the texts agree with the code as it stands, but not with the ruling; see F1.

## Rejected

- Under `batch` the intake agent's notes now also wait for its conclusion, and a run's notes go at once when the run ends instead of after the quiet period, yet the reinterpretation flags only `immediate`.
  Under `batch`, the line that the conclusion owes already sent intake notes at once, and the intake agent's 30-minute limit bounds the new wait.
  A run's notes going sooner shortens a wait without making it longer.
  Neither change is a new meaning a hub would need to act on, so neither is raised.
- `TestFlagTriageFilerWait` asserts on substrings of the flag lines and not on whole lines.
  The test is new and asserts the key, the file and the command of each line, which pins what the operator acts on, so this is not raised in an incremental round.
