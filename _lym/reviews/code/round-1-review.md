---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/dobbyengine/reinterpret.go#FlagTriageBatchCap
    summary: "The diff changes what beam.triage_cadence immediate means, and widens beam.triage_batch_min to cover it, yet ships no configreg.Reinterpretation, which PATTERN-config-layers requires for a hub config value's meaning change."
    fix: "In internal/dobbyengine/reinterpret.go, beside FlagTriageBatchCap, add a flag-only reinterpretation with its own ID constant, for example beam-triage-filer-wait. It returns the hub file's bytes unchanged and flags each place that sets beam.triage_cadence to immediate: the hub beam.yaml, each told worktree's own files read through ownTaskSetting, and the board entries' run_settings through a FlagEntries function modelled on FlagTriageBatchCapEntries. Each flag says that under immediate a note a run's agent or the intake agent files now waits for that agent, up to beam.triage_batch_min, and names a way forward, such as lowering beam.triage_batch_min to shorten the wait. Register it in internal/configreg/configreg.go:165 in the beam module's Reinterpretations list with RunsWithoutFile true, as TriageBatchCapReinterpretationID is. Add its row to the test that covers FlagTriageBatchCap. Then drop the change description's claim that no config reinterpretation ships."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/dobbyengine/triage.go#waitsForItsFiler
    summary: "Under immediate, every note any run's agent files now waits for that run, for up to 240 minutes by default. The Goal says a note a run files is triaged at once, and it keeps the wait only for a driver run or another agent that files notes in a burst."
    fix: "Leave the code in place and defer this to the run's parent, who chooses one of two ways. (a) Accept that every run's agent counts as an agent that files in a burst. (b) Narrow the wait. FiledByRun and FilerInFlight would then hold only for a filer whose recipe is a driver run, or some other burst filer the parent names, so that an ordinary run's note goes at once under immediate. The board task's recipe field, read in internal/beamcli/dobbytriage.go#filingRunsInFlight, is unverified as the signal that marks a driver run."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/dobbyengine/intake.go#markIntakeFiled
    summary: "The Seen section reports an intake note that waited 40 minutes under batch. The diff neither names nor removes that wait's cause, and no commit carries a Root-Cause trailer. The intake strand's name carries no slug, so no filed_by stamp could have held that note."
    fix: "site not found — find what held the note the intake agent filed at 2026-12-14T08:57:53Z. The prime dobby's log at loomyard/.lym/beam/dobby.log shows intake agent ly:intake concluded, report done: true at 08:58:24Z, which sets Triage.LineOwed, and then no triage line and no triage failure until 09:37:47Z. Candidates to check against the code are the held set in advanceTriage (its first-triage, gap and uncovered rules), a ParentBeam that put the note under a beam's dobby, and a chain read that marked the note ChainUnread. Fix the cause you find in a new commit that carries a Root-Cause trailer naming the defect. If the cause lies outside this diff, add a commit with a Root-Cause trailer naming it, and say so in _lym/landing/summary.md. The cause is unverified: the note is no longer on the board."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/triage.go:307
    summary: "When the prime's intake record cannot be read, triageStep returns early in every dobby. No line is posted, no sweep runs and no tick is recorded. Once the gap bound passes, notes filed during the outage enter the held set and are never listed."
    fix: "In triageStep, at internal/dobbyengine/triage.go:307-309, do not return when markIntakeFiled fails. Log the failure once per episode through stepFailed with a dedicated logger.Episode field on daemon, for example d.intakeMarkReads, and go on with the notes unmarked, as concludeIntake does for the same read. Update the triageStep doc so it no longer says this read failing returns an error."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/role-triage.md:9
    summary: "The orch's triage role file still says immediate lists a covered note at once, that beam.triage_batch_min applies under batch alone, and that only a batch note of a run waits for that run. It does not say that intake-agent notes wait for the agent's conclusion."
    fix: "In contracts/orchrole/role-triage.md, reword the beam.triage_cadence and beam.triage_batch_min bullets and the paragraph at lines 15-16 so they say what docs/overview.md now says. Under every cadence but off, a note a run's agent files waits until that run lands, halts, pauses or is cancelled. A note the intake agent files waits until that agent concludes. beam.triage_batch_min bounds both waits. Once the filer ends, its notes go on one line at once."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger section calls the door two-way, but the diff changes what a config setting means. Under beam.triage_cadence immediate, a run's or intake agent's note now waits, and beam.triage_batch_min now bounds that wait."
    fix: "In _lym/landing/summary.md under ## Merge danger, change the line to **Door:** one-way. Keep **Blast radius:** dobby."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/dobbytriage.go:125
    summary: "FiledByRun is set for any non-empty filed_by, including a slug that names no task, such as a beam's, and a run whose records do not read. Such notes never wait, yet triageLineGoes sends a line for each one as soon as it is filed, which splits a burst under batch."
    fix: "In triageNotes, set FiledByRun only when filingRunsInFlight read the filer's run: return that set from filingRunsInFlight beside the in-flight map, or key it there, and leave FiledByRun false for a filer slug that names no task in a run status or whose run did not read. Add a row to TestHubIntakeDeps_ReadsTheBoard for a note whose filed_by names a beam."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/intake.go:87
    summary: "A beam's dobby holds an intake-filed note under that beam while the agent runs. At the conclusion, though, only the prime's state gets LineOwed, so under batch the note then waits out beam.triage_quiet_min instead of going at once."
    fix: "Make the line at once reach every dobby that held intake notes. One way: have markIntakeFiled set a FilerInFlight-like mark and remember, in the dobby's own TriageState, the StartedAt of the record it saw, then set LineOwed in that dobby's state once a later tick finds the record gone. Another way: mark a note from the intake agent the same way FiledByRun marks a run's note, so triageLineGoes sends it at once once it is fresh. Unverified: whether any intake-filed note lands under a beam on this hub."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/triagesetting.go:24
    summary: "The TriageSetting.BatchMin field doc and README.md lines 88-90 still describe beam.triage_batch_min as the wait before a batch lists a note, and the README says nothing of intake-agent notes waiting."
    fix: "In internal/dobbyengine/triagesetting.go:24, say that BatchMin also bounds a note's wait for the agent that filed it, under immediate as under batch. In README.md lines 88-90, add that a note the intake agent files waits until that agent concludes, and that a filer's notes then go together at once, under every cadence but off."
---

### [BLOCKING] A meaning change to beam.triage_cadence immediate ships no reinterpretation

**Location:** internal/dobbyengine/reinterpret.go#FlagTriageBatchCap

**Issue:** `waitsForItsFiler` (`internal/dobbyengine/triage.go:96-99`) now holds a filer's notes under `immediate` too, so `immediate` no longer lists every covered note as soon as it is filed. `beam.triage_batch_min`, which used to act under `batch` alone, now bounds that wait.
`PATTERN-config-layers` (Config reinterpretation) says a binary that changes a hub config value's meaning carries a `configreg.Reinterpretation` that rewrites the value or flags it with a way forward.
The repository has a precedent for this key family: `TriageBatchCapReinterpretationID` / `FlagTriageBatchCap`, registered at `internal/configreg/configreg.go:165`.
The change description argues that no reinterpretation is needed only for `triage_batch_min`, because its values are still counts of minutes. It does not address `immediate`.
No commit carries a `Pattern-Departure:` trailer.

### [MEDIUM] Every run's notes wait under immediate, while the Goal lets only burst filers wait

**Location:** internal/dobbyengine/triage.go#waitsForItsFiler

**Issue:** The Goal's `## Idea` says that a note the operator, the orch or a run files is triaged at once on the hub's `immediate`. It makes the intake pass the exception, and then extends that exception to "a driver run or any other agent that files notes in a burst".
`FiledByRun` is set from any `filed_by` stamp (`internal/beamcli/dobbytriage.go:125`), so the diff holds the notes of every run, not only a driver run's.
The Goal can also be read as calling every run's agent a burst filer. Because of that ambiguity, this goes to the parent rather than being fixed by revert.

### [MEDIUM] The cause of the reported 40-minute wait is neither found nor removed

**Location:** internal/dobbyengine/intake.go#markIntakeFiled

**Issue:** The intake strand is named `<shortname>:intake` and carries no slug (`intakeagent.Role`, `agentname.Parse`), so `stampFiledBy` (`internal/boardengine/taskguard.go:25-38`) gives its notes no `filed_by`. The old run hold could not have held the note.
The prime dobby's log shows the intake agent concluding at 08:58:24Z. That sets `LineOwed`, which under the old `triageLineGoes` sends a line over any fresh note. Yet no triage line or triage failure appears before 09:37:47Z.
Something else held the note. The diff adds a new hold and leaves whatever that was in place.
The single commit, fa1b9cc3d, carries no `Root-Cause:` trailer, and the change description does not address the cause.

### [MEDIUM] An unreadable intake record halts triage in every dobby

**Location:** internal/dobbyengine/triage.go:307

**Issue:** `triageStep` now returns an error when `markIntakeFiled` cannot read the prime's intake record. In that case `advanceTriage`, `postTriage` and the sweep are all skipped, and `runTriage` does not record the tick.
Before this diff, triage did not depend on that record. Every dobby reads the same record, so one corrupt or locked file stops triage hub-wide.
After an outage longer than the gap bound, the `filedInGap` rule holds the notes filed during it.

### [MEDIUM] The orch's triage role file contradicts the new wait

**Location:** contracts/orchrole/role-triage.md:9

**Issue:** The orch acts on this file. Lines 9, 12 and 15-16 still say that `immediate` lists a covered note at once, that `beam.triage_batch_min` acts under `batch`, and that only a `batch` note of a run waits for that run. Intake-agent notes are not mentioned.

### [MEDIUM] The Merge danger door is called two-way although a setting's meaning changes

**Location:** _lym/landing/summary.md

**Issue:** The rubric makes a `two-way` call a finding when the diff changes what a config setting means. Here the diff changes `beam.triage_cadence: immediate` and widens `beam.triage_batch_min`, as described under F1.

### [LOW] FiledByRun marks notes whose filer is no run that was read

**Location:** internal/beamcli/dobbytriage.go:125

**Issue:** `filingRunsInFlight` (`internal/beamcli/dobbytriage.go:161`) documents that a filer's slug may name no task, such as a beam's. Such a note never waits, but it carries `FiledByRun`.
The `FiledByRun` branch of `triageLineGoes` therefore sends a line on each such note as soon as it is filed, even under `batch`. This splits a burst into one line per note.
A run whose records do not read hits the same path.

### [LOW] A beam's dobby does not send intake notes at once after the conclusion

**Location:** internal/dobbyengine/intake.go:87

**Issue:** Only the prime's dobby runs `intakeStep` (`internal/beamcli/dobbydeps.go:625-639`), and only its state gets `LineOwed`.
A beam's dobby holds intake-filed notes while the prime's record stands, because it reads that record through `markIntakeFiled`. After the conclusion it has no owed line and no `FiledByRun`, so under `batch` it waits out the quiet period instead of sending the notes at once.

### [LOW] The BatchMin field doc and README still describe the old wait

**Location:** internal/dobbyengine/triagesetting.go:24

**Issue:** `TriageSetting.BatchMin` and `README.md:88-90` describe `beam.triage_batch_min` as the wait before a batch lists a note. `waitsForItsFiler` now also uses it to bound the filer wait under `immediate`.

## Rejected

- No fork finding was rejected. The correctness lens's own non-finding stands: a failed `LineOwed` write after a successful conclusion is a narrow failure path whose notes still go within their quiet period.
- Test economy: the renamed run case and the new intake case each tell the new behaviour from the old. The old code would send `lasting` on the first line, `ending` only after its quiet period, and `issue-early` at once; each assertion catches its break. Neither test is redundant.
- A note the operator files during an intake pass that names one of the listed issues is held along with the agent's notes. The Goal does not cover this case, and the hold is bounded, so it is no finding.
