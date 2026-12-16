---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    carries: F7
    location: _lym/discussion/decision-record.md:60
    summary: "D2 has the arbiter's budget accept backwards: the accept of an all-deferred round is open at `halts` and closed at `full` today, so the change widens the arbiter at `full` unannounced, and the escalation that is new at `halts` is named nowhere."
    fix: "In D2's arbiter bullet, replace `as at `full` today` and `At `halts` this opens an accept that today goes to the parent` with the facts. `budget-accept` ships as `lym` at `halts` and `none` at `full` (internal/stopclass/actions.go), and RuleBudget closes the accept on any other verdict (internal/arbiterstop/budget.go). So the accept stays as it is at `halts` and opens at `full`, bounded by a green gate, readable inputs and a current fixer report that defers every open BLOCKING finding. State what is new at `halts`: `blocking-escalate` is `none` there, so on a Bouncer row that does not set `blocking_escalates`, a round past its budget with an open BLOCKING finding is settled by the Bouncer's soft-cap rule today, and after the change it escalates to the arbiter. Say that the arbiter hands a round on only once the segment's one continue is spent or refused, since D2 keeps that continue. In the list of changes a hub at `halts` sees, replace `its accept of a deferred round` with that escalation. Beside the list, state that a hub at `full` gets the accept as new, and have D10's notice name both. In the D2, D3 arbiter criterion, add `once the segment's one continue is spent` to the round with an undeferred BLOCKING finding or a red gate."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    carries: F2
    location: _lym/discussion/decision-record.md:248
    summary: "D8's triage record has no stated end: a record past its deadline or one that cannot be concluded mails the orch on every dobby tick and blocks every later triage start, and the record keeps the ended strand's board writes open while a hand-on is owed."
    fix: "In D8's Triage bullet, replace the sentence on a record the dobby fails to conclude or one past its deadline. State these rules. (1) Past its deadline, moved out by usage-limit waits as today, the dobby ends the agent, owes the line's hand-on and mails it once; once it is mailed, the notes enter the triage memory and the record is removed, so the next line starts an agent. (2) A conclusion step that fails is tried again on later ticks and logged once per episode, and a hand-on already mailed is marked on the record, so no retry or restart mails it twice. A report that does not read waits for the deadline, since it may be caught mid-write. (3) An agent an older build left in the state record is concluded from that entry alone, and the bare record beside it goes with it. A record with no such entry that does not decode or lacks the deadline or the attempt directory, which a crash of an older build can leave, is removed with no mail, since its notes were never marked and stay fresh; today `startTriageAgent` in internal/dobbyengine/triageagent.go removes such a record at the next start. (4) The dobby marks the record ended before it stops the strand, and `checkTriageStrand` in internal/boardengine/triageguard.go refuses the strand's writes from then on, because `endTriageAgent` removes the record today so that a strand whose stop failed can write nothing. Extend the D8 `dobbyengine` criterion with an agent past its deadline whose line is mailed once and whose record then goes, and with a refused write of an ended strand."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:250
    summary: "`lym board triage start` refuses a whole line over one note it may not take, and the dobby's own lines can hold such a note, so one standing `Decision for <slug>:` note keeps the triage agent from starting, and a mixed line hands the orch notes an `operator` override keeps."
    fix: "In D7 and D8, make the dobby's line and the verb use one filter. In D7, state that where `note-to-task` answers `module` the dobby leaves a note titled `Decision for <slug>:` out of a triage line as it does out of a sweep line; `covered` in internal/dobbyengine/triage.go has no title check today, only `sweepCandidates` has. State too that the dobby splits each level's notes by the verdict `note-to-task` gives each note under its own cell overrides, where `postTriage` groups by level alone today, so notes whose cell reads `operator` go on a line of their own with the instruction to put them to the operator. In D8's bound, replace the refusal per note with this: the verb reads each listed note again, leaves out each one it may not take, names those in its output, writes only the others into the triage record and starts the agent over them, and refuses only when none is left. State that a line with no note left is dropped and not mailed to the orch, since the next board read no longer covers those notes. Keep the refusal's way forward for a caller at `halts`, where every note's cell fails. Add a line holding a decision-titled note and a note under `note-to-task@full: operator` to the module flow test."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    carries: F8
    location: _lym/discussion/decision-record.md:326
    summary: "D10's once-only drop of `drift.judge_ask_parent: false` misses a tracked worktree file the marked walk does not reach, such as one mid-merge, and the leftover `false`, which `halts` and `full` override today, then stops that run's judge from asking its parent."
    fix: "In D10's drift bullet, keep the one marker per change for the hub base file, the profile blocks and the entries' `run_settings`, and give worktree files a marker of their own each: the walk drops the key from a worktree's tracked drift.yaml once, and commits the drop together with a tracked marker in that worktree's records, so a worktree skipped mid-merge is carried on a later walk, another machine's walk drops no `false` set since, and a pair forked later inherits the marker. State that a worktree's local layer is carried once per machine, beside the build stamp, as `carryAutonomyLevels` in internal/hubreconcile/reinterpret.go does. The marker's file name and place under `_lym` are unverified: PATTERN-lym-files decides them. Add a worktree that is mid-merge at the first walk to the D1, D10 criterion."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:interactions
    carries: F12
    location: _lym/discussion/decision-record.md:225
    summary: "D7 makes a sweep line wherever the note's own cell answers `module`, so a project at `full` under a worktree at `halts` still gets sweep and triage lines, for which no decision gives the run relay an instruction while the module does not run."
    fix: "In D7, state that the dobby makes a sweep line only while the module runs and `note-to-task` answers `module` for the note, which keeps `no sweep line goes out at halts` true. State the instruction a triage line gets from the run relay when its notes' cell answers `module` and the module does not run: put it to the operator, as D6's bound says such steps wait for the operator. In D8, have `lym board triage start` refuse as well where the worktree's own level does not run the module, so an orch at `halts` cannot start the agent over such a project's notes."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    carries: F13
    location: _lym/discussion/decision-record.md:270
    summary: "The module's intake still does less than the timed step it replaces: the verb's output cannot tell it when a failed issue is closed, each agent's line names a waiting issue again, and the timer ignores the holds today's step obeys."
    fix: "In D8's Intake bullet, state that `lym board intake start` also prints the left-out issues a fresh listing still shows open, since `intakeStart` in internal/boardcli/intakestart.go prints only the issues it takes and those waiting, and that the module drops a failed issue from its memory only when that list lacks it. State that the module passes the waiting issues already named as well, and that the verb keeps those out of the agent's record, so a conclusion's line names each once, as `listIntake` in internal/dobbyengine/intake.go does. State that the conclusion handed over carries the failed and waiting issue numbers. In D7, state that the dobby runs the intake timer only while it schedules, with no anchor change, adopt hold or owed catch-up, as internal/dobbyengine/loop.go does for `intakeStep` today. State that with `intake@full: operator` the timer does nothing and mails no one, as the timer does today where the cell gives lym no step. Extend the module flow test's intake case with a second interval in which the failed issue is still open."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:interactions
    carries: F14
    location: _lym/discussion/decision-record.md:267
    summary: "D5's claim that the carried `Offered` map keeps the module from offering a standing draft again is false: the map holds digests and D8 compares `revised`, so every standing draft is offered once more after the upgrade, and a project's offer has no stated comparison."
    fix: "In D8's Release bullet, state what an offer compares: the `revised` of the draft, and for a project's offer the `revised` of the project and of each draft member, since `offerFingerprint` in internal/autonomyengine/release.go digests all of them. State that `lym board release-offers` prints each of those. In D5, state how the carried maps convert: at the takeover each slug of `Offered` is recorded as offered at the `revised` values the first `release-offers` read gives it, and each `Pending` entry keeps its wait's start with those values. Name the bound: a draft changed between the old module's last tick and that first read is not offered again until its next change. Add a draft the old module had already offered to the D5 criterion, with no second offer."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:interactions
    carries: F20
    location: _lym/discussion/decision-record.md:152
    summary: "D4 states the override rule for every `operator` or `orch` cell and lists its exceptions without the rows closed today, so read as written it opens `end-review`, `set-autonomy`, `feature-note`, `profile-or-project` and `vet-issue` to an `orch` override."
    fix: "In D4, add to the `stopclass.AllowedOverrides` sentence that the rows closed to overrides today stay closed at both levels: `feature-note`, `profile-or-project`, `set-autonomy`, `end-review` and `vet-issue`, the rows internal/stopclass/actions.go marks `noOverride`. Give the reason for `end-review`: PATTERN-landing ends a pull request's review only on the operator's word, whatever the run's autonomy. Add to the D1, D4 criterion that these rows take no override."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:interactions
    carries: F21
    location: _lym/discussion/decision-record.md:146
    summary: "D4's rule that at `full` the orch promotes a note only on a module mail contradicts its own `research-note` row: triage and sweep lines leave such a note to the orch, so no mail ever hands it over and the note waits for good."
    fix: "In D4, limit the sentence to the steps `note-to-task` covers and name the exceptions: at `full` the orch bundles, promotes or skips a note on its own only where another row gives it the step, `research-note` for promoting a research note that waits on no open entry and `note-remove-merge` for removing or merging notes. State that triage and sweep lines go on leaving out a research note that row gives the orch, as `orchPromotesResearch` in internal/dobbyengine/triage.go decides today, so the orch finds it on its own reads of the board."
  - id: F10
    severity: LOW
    class: design
    origin: lens:bound-breaker
    carries: F1
    location: _lym/discussion/decision-record.md:175
    summary: "Three details of D5's takeover do not hold: the old tick record still reads as fresh for up to five minutes, creel offers no read of part of a mailbox by reply, and a taken-over hold that rests on a held round has no rule left to settle it."
    fix: "In D5, state that the run relay removes the old `autonomy/tick.json` at the takeover, since `orchroute` reads it as fresh until `StaleAfter` has passed and an older binary would route a post there meanwhile. State that it reads the `AUTONOMY` mailbox once at the takeover even when the taken-over record holds no entry, so a post already waiting is handled then. Replace `It reads no other message there` with this: the run relay reads the whole mailbox, since GoClient.ReadAll in internal/creelcli/goclient.go acknowledges all unread mail together, and acts only on replies to taken-over originals and on run posts; it logs and drops the rest, which the module never reads. State that a taken-over held halt that rests on an escalated round and still owes its hold or line is dropped, since D3 removes the held-round reading it is judged by."
  - id: F11
    severity: LOW
    class: design
    origin: lens:walkthrough
    carries: F15
    location: _lym/discussion/decision-record.md:284
    summary: "When the mail after the tidy removals fails, the dobby hands the report over again, and the module finds the notes gone and reports them as skipped, so the orch is never told what was removed."
    fix: "In D8's Tidy bullet, state that the module keeps in its cache, per report path, what it removed and what it skipped with why, written as each removal succeeds, and that a report handed over again is mailed from that memory. The memory goes once the mail is out. Have D7 say that a tidy report whose mail failed is handed over again on a later tick."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:interactions
    carries: F30
    location: _lym/discussion/decision-record.md:364
    summary: "D12 still makes the glossary's `task` line depend on the parent's answer on promote and release, which the added F25 entry gives, and the Open risks line that asks the question still stands although that entry says it goes."
    fix: "In D12, delete the sentence `The `task` line holds while D8 leaves promote and release with the triage agent; should the parent give them to the module, the line stays as it is.` Under `## Open risks`, delete the one bullet on promote and release and write that none is open. In the support log's Question ledger, mark Q11 as resolved by the parent's added entry on F25, and in its `## Review rounds` line name that entry as F25's answer."
prior:
  - id: F1
    status: open
    answer: "The questions in flight are settled: the run relay keeps a client signed AUTONOMY while an entry stands. The disposition's reason that no new run post reaches the mailbox holds only once the old tick record is stale, so the rest is carried at LOW."
  - id: F2
    status: open
    answer: "The record now carries every field the conclusion reads, but the fix left it with no end and kept the board's write guard open."
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: open
    answer: "D2 now decides the deferred case, but states today's behaviour the wrong way round for `halts` and `full`."
  - id: F8
    status: open
    answer: "Each place has its step; the one marker for worktree files passes over a worktree the walk skips."
  - id: F9
    status: resolved
  - id: F10
    status: resolved
    answer: "The list of changes at `halts` exists; its wrong item on the arbiter's accept is carried under F7."
  - id: F11
    status: resolved
  - id: F12
    status: open
    answer: "The outcomes and the triage memory are stated; the sweep line under a worktree at `halts` is not settled for a project at `full`."
  - id: F13
    status: open
    answer: "The memory has a place, but the verb's output does not give the module what that memory needs."
  - id: F14
    status: open
    answer: "The new verb gives the facts; the carried offer memory cannot be compared with `revised`."
  - id: F15
    status: open
    answer: "The report and the timeout line now reach the orch; the retry after a failed mail loses what was removed."
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: resolved
  - id: F20
    status: open
    answer: "The module's rows are closed at `halts`; the rule now omits the rows that are closed today."
  - id: F21
    status: open
    answer: "The hand-on mail carries its instruction; the answer on the orch's own steps at `full` contradicts the `research-note` row."
  - id: F22
    status: resolved
  - id: F23
    status: resolved
  - id: F24
    status: resolved
  - id: F25
    status: resolved
    answer: "Settled by the added entry `Added after Discussion (parent, 2026-12-16): F25: D8 stands; the module promotes and releases through the triage agent`."
  - id: F26
    status: resolved
  - id: F27
    status: resolved
  - id: F28
    status: resolved
  - id: F29
    status: resolved
  - id: F30
    status: open
    answer: "The `task` line is in D12; its condition on the parent's answer is now settled and stale."
  - id: F31
    status: resolved
---

# Discussion review, round 2

The fixes settled most of round 1.
Three problems block: D2 describes today's budget rule the wrong way round, the triage record never ends, and the new triage verb refuses lines the dobby itself makes.
The other findings are what the fixes left over.

On the focus question whether a `settle: operator` halt reaches Slack once: it does.
The dobby posts the knock-off, and D5's run relay holds the run and posts nothing.

### [BLOCKING] D2 states the arbiter's budget accept backwards

**Location:** `_lym/discussion/decision-record.md:60`

**Issue:** D2 says the arbiter may accept a round whose open BLOCKING findings are all deferred "as at `full` today", and that at `halts` this opens a new accept.
The code has it the other way round.
`budget-accept` in `internal/stopclass/actions.go` ships as `lym` at `halts` and `none` at `full`, and `RuleBudget` in `internal/arbiterstop/budget.go` closes the accept on any verdict but `lym`.
The board entry says the same.

- A hub at `full` gets a weaker accept that the record calls unchanged, and D10's notice does not name it.
- A hub at `halts` is told of an accept it already has.
- The real change at `halts` is missing. `blocking-escalate` is `none` there, so on a Bouncer row without `blocking_escalates` the soft-cap rule settles a round past its budget with an open BLOCKING finding; after the change that round escalates.

D2 and its criterion also hand "every other such round" to the parent, while D2 keeps the segment's one continue, which the arbiter takes first.

### [BLOCKING] The triage record never ends, and it keeps the ended agent's writes open

**Location:** `_lym/discussion/decision-record.md:248`

**Issue:** D8 sends a record past its deadline, or one the dobby fails to conclude, to the orch "on each conclusion attempt".
`runTriage` attempts a conclusion on every tick, and no sentence says that such a record is removed.
An ordinary timeout, as written, mails the orch every tick to make tasks from the same notes, and the verb refuses every later line because a record stands.
Today the hand-on is posted once, and the record goes when the agent ends.

- A crash of an older build between its record write and its state write leaves a record with no deadline or directory. Today the next start clears it; under D8 nothing does.
- `.lym/beam/triage.json` is also the board's write guard. `endTriageAgent` removes it so that a strand whose stop failed can write nothing. D8 keeps it while a hand-on is owed, so such a strand can still make and release tasks.

### [BLOCKING] One note the verb may not take stops the whole triage line

**Location:** `_lym/discussion/decision-record.md:250`

**Issue:** The verb refuses when a listed note fails its check, and D6 sends a failed verb's line to the orch with the instruction to make the tasks.
The dobby's own triage lines can hold such notes.

- `covered` in `internal/dobbyengine/triage.go` has no check for the `Decision for <slug>:` title, and `postTriage` lists every covered note, seen ones included. One decision note labelled `bug` or `enhancement` at `full` is then on every triage line, and the agent never starts from one while it stands.
- `postTriage` groups by level and not by cell. A root-driven beam that sets `note-to-task@full: operator` shares a line with notes whose cell reads `module`. The refusal then gives the orch the step for all of them, against the operator's override.

Today the triage agent leaves such a note out and works the rest.

### [MEDIUM] The drift carry passes over a worktree the walk skips

**Location:** `_lym/discussion/decision-record.md:326`

**Issue:** The walk skips a worktree that is mid-merge and sees only the worktrees on its machine.
The comment on `RenameWorktreeValues` in `internal/dobbyengine/reinterpret.go` gives that as the reason it uses no marker.
With one marker, a skipped worktree keeps `judge_ask_parent: false`, which then counts at both levels, so that run's judge stores its rulings with no word from the parent.

### [MEDIUM] A project at `full` under a worktree at `halts` still gets lines no one can settle

**Location:** `_lym/discussion/decision-record.md:225`

**Issue:** D6 says such a project gets no module and its steps wait for the operator.
D7's condition for a sweep line is the note's own cell, which reads `module` there, so a sweep line goes out.
The run relay then holds a `module` verdict, and no decision says which instruction that gives.
The new verb's cell check also passes there for an orch.

### [MEDIUM] The module's intake memory lacks the facts it needs

**Location:** `_lym/discussion/decision-record.md:270`

**Issue:** The module keeps a failed issue out "until a listing no longer shows that issue open", but a left-out issue appears nowhere in the verb's output, so the module cannot tell closed from left out.
The verb also puts every untrusted issue in the agent's record, so each conclusion names the same waiting issues again.
D7's timer names none of the holds under which `internal/dobbyengine/loop.go` skips the intake listing today.
D6's `operator` branch would also mail the orch at each interval where `intake@full` is set to `operator`.

### [MEDIUM] The carried offer memory cannot match `revised`

**Location:** `_lym/discussion/decision-record.md:267`

**Issue:** `Offered` and `Pending` hold digests of the entries, and D8 compares `revised` instead.
No digest equals a time, so every standing draft is offered again after the upgrade, which D5 says cannot happen.
A project's digest also covers its draft members, and D8 gives one `revised` per draft.

### [MEDIUM] D4's override rule omits the rows that are closed today

**Location:** `_lym/discussion/decision-record.md:152`

**Issue:** D4 allows `operator` and `orch` on every `operator` or `orch` cell and lists its exceptions.
The rows marked `noOverride` in `internal/stopclass/actions.go` are not among them, so the sentence as written allows `end-review@full: orch` and `set-autonomy@full: orch`.
PATTERN-landing ends a review only on the operator's word, whatever the run's autonomy.
This is MEDIUM because only the operator sets an override and the existing code keeps the rows closed.

### [MEDIUM] D4 bars the orch from the research notes its own table gives it

**Location:** `_lym/discussion/decision-record.md:146`

**Issue:** D4 says that at `full` the orch promotes a note only on a mail from the module.
Its table gives `research-note` to the orch at `full`, and both `covered` and `sweepCandidates` leave such a note out of every line.
No mail ever names it, so under D4's rule it is never promoted.

### [LOW] Three details of the mailbox takeover

**Location:** `_lym/discussion/decision-record.md:175`

**Issue:** The old tick record stays on disk and reads as fresh for up to five minutes, so an older binary can still route a post to `AUTONOMY`.
With no entry in the taken-over record no one reads that post until creel's fallback moves it to the orch, which is why this is LOW.
`ReadAll` acknowledges the whole mailbox, so the run relay cannot leave other mail unread there.
A taken-over hold that rests on an escalated round is judged by the held-round reading D3 removes.

### [LOW] A tidy report mailed on a retry misreports the removals

**Location:** `_lym/discussion/decision-record.md:284`

**Issue:** The module removes the notes and then mails the report.
When that mail fails and the report is handed over again, the re-check finds the notes gone and lists them as skipped.

### [LOW] The answered question on promote and release still stands

**Location:** `_lym/discussion/decision-record.md:364`

**Issue:** The parent's added entry settles the question and says the Open risks line goes.
That line still stands, as do D12's condition on the parent's answer and the open Q11 in the support log.

## Rejected

- **One reconcile notice does not name every change (bound-breaker B10, walkthrough W10).** True that the walk sends several mails, but which mail carries which line is the plan's to settle, and a new finding this round must be BLOCKING.
- **D6's reason for the unscoped program name is false (handler).** `agentname.Parse` refuses an upper-case role, so the board would not read `<shortname>:<slug>:AUTONOMY` as a run agent's either. The name D6 picks still works as D6 says, so nothing breaks.
- **The research-note contradiction as BLOCKING (interactions I2).** Kept at MEDIUM under F21: the table's row is explicit, and one sentence needs a limit.
