---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: "lens:interactions"
    location: _lym/discussion/decision-record.md:133
    summary: "D5's takeover loses questions in flight: the orch's reply to an old forward goes to the AUTONOMY mailbox after the one-time drain, and creel lets only the holder AUTONOMY answer, settle or mark the taken-over originals."
    fix: "In D5, replace the one-time drain. State that the run relay keeps a creel client signed AUTONOMY beside its own for as long as the taken-over record holds an entry, reads that mailbox on every tick until then, and answers, settles and marks the taken-over originals under that name. State that a run's post an older binary still sends to AUTONOMY is handled the same way, and for how long after the last entry is gone the mailbox is still read. State that the autonomy module writes no tick record at the old path `autonomy/tick.json`, since an older binary's orchroute reads it as a live relay. State that the record's `Offered` and `Pending` maps go to the autonomy module, so it offers no standing draft again. Extend the D5 acceptance criterion with a reply that arrives after the first tick."
  - id: F2
    severity: BLOCKING
    class: design
    origin: "lens:walkthrough"
    location: _lym/discussion/decision-record.md:177
    summary: "D8 has the dobby conclude the triage agent from a record naming only the strand and the notes, but the conclusion also needs the marks, sweep flag, level, deadline, directory, waits and owed hand-on that today's state entry holds."
    fix: "In D8's Triage bullet, state what the verb's payload and the triage record carry: the notes with their new and due marks, the sweep flag, the line's level, the strand's GUID and name, the start time, the deadline, the attempt directory, the release flag, each note's waits, and the owed hand-on once the agent ended. State that the verb refuses while any record is unconcluded, not only while its strand is live, so an owed hand-on is never overwritten. State that the dobby concludes an agent an older build left in the state record's triage-agent entry. Add both cases to the D8 `dobbyengine` criterion."
  - id: F3
    severity: BLOCKING
    class: design
    origin: "lens:bound-breaker"
    location: _lym/discussion/decision-record.md:175
    summary: "`lym board triage start` states no bound on its caller, the cell it needs or the notes it takes, so a run's agent can have a task made and released from its own note, which the board refuses that agent."
    fix: "In D8, state the verb's bound: it refuses a run agent's session, as boardengine.IsRunAgentSession judges it; it refuses unless `note-to-task` answers `module` at the notes' level, and says what an orch or the operator gets who calls it at `halts`; and it reads each listed note again and refuses one that is no open note under the worktree's beam, is a Sketch, is parked, carries outsider text or `triage_skip`, is a feature note the operator keeps, or is titled `Decision for <slug>:`. Say what the verb can let through within that bound. Add the caller and cell refusals to the one `boardcli` test D8 asks for."
  - id: F4
    severity: BLOCKING
    class: design
    origin: "lens:interactions"
    location: _lym/discussion/decision-record.md:176
    summary: "D8 builds the triage prompt from the rows at the worktree's level while D4 binds the release to the line's level, so a place that keeps `release-draft` with the operator can have its tasks released."
    fix: "In D8, replace `its prompt built from the rows at the worktree's level` with a per-note reading. The prompt's writes and the record's release flag are read at each listed note's own level and cell overrides, and the release opens only where `release-draft` answers `orch` for every listed note and, for a line of several notes, for the project bundled fixes go to, as `triageReleases` in internal/dobbyengine/triage.go decides today. Make D4's sentence on the release say the same."
  - id: F5
    severity: BLOCKING
    class: design
    origin: "lens:existing-paths"
    location: _lym/discussion/decision-record.md:214
    summary: "D10's fold reaches only the hub base file, so a beam's own `task-from-note@full: operator` reads as unset after the upgrade, the module takes the step, and every later beam config write there is refused."
    fix: "In D10, state that the fold and the drop of removed cells also run on each walked worktree's tracked beam.yaml, on every walk, committed with that worktree's reconcile, beside the value rename `RenameWorktreeValues` does today. State that a cell of a removed row or of the level `off` that a file still holds is skipped and blocks no config write, as `removedAutonomyRows` in internal/dobbyengine/autonomycells.go does for a dropped row. Add a beam worktree's beam.yaml holding `task-from-note@full: operator` to the D10 criterion. Note that of the folded rows only `task-from-note` takes an override today."
  - id: F6
    severity: BLOCKING
    class: design
    origin: "lens:bound-breaker"
    location: _lym/discussion/decision-record.md:59
    summary: "D2 rests the knock-off on a false premise: SlackReach does not gate today's post, it only decides whether the orch also gets the line, so gating on it leaves a standing stall told to no one while the slack button is off."
    fix: "In D2's `knock-off` bullet, drop `the same check that gates today's post at full` and state today's behaviour: the post always goes out, and while the orch's slack button is off or unreadable the same line also goes to the orch. Either keep that at every level, or state the gate as new and say that a stall whose check fails is recorded as posted and its line goes to the orch. Correct the Constraints line on the combined result with `stall-watch-fixes`, which repeats `wherever SlackReach holds`."
  - id: F7
    severity: BLOCKING
    class: design
    origin: "lens:bound-breaker"
    location: _lym/discussion/decision-record.md:51
    summary: "D2's claim that the budget rules never overlap is false: `budget-accept` accepts a round over open BLOCKING findings the fixer deferred, the very round `blocking-escalate` hands on, and a clean round past its budget is accepted by the Bouncer, not the arbiter."
    fix: "In D2, replace the arbiter bullet and the rationale sentence on the two rules with what the code does. The Bouncer itself accepts a clean round past its budget, and a budget escalation reaches the arbiter only over an open BLOCKING finding, a red gate or an unreadable input. Then decide and state the one open case, today open at `halts` and closed at `full`: whether the arbiter may accept a round whose every open BLOCKING finding the fixer report defers. State that the segment's one continue past a spent budget stays. Reword the D2, D3 arbiter criterion to match, since no clean round reaches the arbiter at cause budget, and name the deferred case in it."
  - id: F8
    severity: MEDIUM
    class: design
    origin: "lens:interactions"
    location: _lym/discussion/decision-record.md:217
    summary: "D10 drops every explicit `drift.judge_ask_parent: false`, but a reinterpretation on the beam and profiles modules never receives drift.yaml, and a drop on every walk would delete a `false` the operator sets after the upgrade, which D2 makes a live choice."
    fix: "In D10, name the step that drops the key in each place: a reinterpretation registered on the drift module for the hub base file, one on the profiles module for drift settings in its blocks, and a carry for worktree files, local layers and entries' `run_settings`. State that each runs once, behind a marker, and why: the key is live at both levels afterwards."
  - id: F9
    severity: MEDIUM
    class: design
    origin: "lens:existing-paths"
    location: _lym/discussion/decision-record.md:212
    summary: "D10's claim that local layers are carried on every walk as the earlier level renames are is false: that carry ran once per machine behind a marker and never rewrites the prime's local file."
    fix: "In D10, state that the rename of `off` and `false` to `halts` runs on every walk in tracked worktree files and `run_settings`, as today, and that its carry into local layers is new in running with no marker. State what happens to the prime's local file: rewritten too, or flagged in the notice with the command that sets `halts` there."
  - id: F10
    severity: MEDIUM
    class: design
    origin: "lens:interactions"
    location: _lym/discussion/decision-record.md:74
    summary: "D2's claim that a hub setting none of the keys sees no change is false at `halts`: `beam.orch_wake_batched` ships as `landing,lym-settle`, so landings and lym settles that wake the orch at once today wait for the batched report."
    fix: "In D2, replace the claim with the changes a hub at `halts` gets with no key set: landings and lym settles go to the batched report, and the answerer, the nudge, the piecer, the knock-off post, the landing re-run, the arbiter's rulings, extra round and hand-backs, and the hold on a `settle: operator` halt now run there. Add `beam.orch_wake_batched` and its default to Constraints. Have D10's notice, or the change description, name these changes."
  - id: F11
    severity: MEDIUM
    class: design
    origin: "lens:existing-paths"
    location: _lym/discussion/decision-record.md:64
    summary: "The `drift-judge` row also forces `drift.judge_interactive` off and decides whether an unanswered ask to the parent halts the run, and the record replaces neither."
    fix: "In D2, state what `drift.judge_interactive` does at both levels once the row goes, and which rule core keeps when the judge's ask to the parent ends unanswered: today's `Autonomous` rule at `halts` and `full`, which halts with the rulings unstored, or the rule of `off`, which lets them stand. Add the key and its default `false` to Constraints, and have D10's notice name each layer that sets it to `true`. Where the halt rule stays, have the change correct the template comment of `judge_ask_parent`, which says an unanswered deadline leaves the rulings as written."
  - id: F12
    severity: MEDIUM
    class: design
    origin: "lens:existing-paths"
    location: _lym/discussion/decision-record.md:155
    summary: "The record does not say when a handed triage line's notes enter the dobby's triage memory, so a dropped line's notes may wait a day, or a line mailed to the orch may go out again on every tick."
    fix: "In D7, state the hand-over's outcomes and what each does to the triage memory: started, where the conclusion marks the notes; mailed to the orch, where they are marked at once; and dropped because an agent runs, where they stay fresh for a later tick. State what becomes of a handed line when the dobby restarts between the hand-over and the step. State whether a sweep line goes out at `halts`, where none does today. Correct D6's `since the dobby lines the notes again when due` to match, and check the dropped case in the module flow test."
  - id: F13
    severity: MEDIUM
    class: design
    origin: "lens:walkthrough"
    location: _lym/discussion/decision-record.md:184
    summary: "`lym board intake start` does less than the timed step it replaces: it restarts an agent every interval over an issue that keeps failing, and it tells no one of issues that only wait for vetting."
    fix: "In D8's Intake bullet, state where the dobby's memory of failed and already named waiting issues goes, and that the start leaves out an issue an earlier agent reported failed until a listing no longer shows it open. State that the module mails the orch the `waiting` issues the verb prints, each once, when no agent starts. State what owes triage its line after a listing that started no agent. Cover the failed and waiting cases in the one module flow test."
  - id: F14
    severity: MEDIUM
    class: design
    origin: "lens:interactions"
    location: _lym/discussion/decision-record.md:167
    summary: "Release offers as today's module makes them need facts `lym board list` does not print, above all which drafts a raddle run filed, so the module would offer drafts that are never offered today."
    fix: "In D7 or D8, name the verb that gives the module each fact `planOffers` and `offerDrafts` in internal/autonomyengine/release.go read today: the drafts the raddle store lists as filed, the type and module labels, the project bundled fixes go to, the wait graph, and the change that offers a draft again, for which the listing's `revised` can stand in for today's digest of the whole entry. Either add a board verb that prints the planned offers, with its bound stated as read-only, or list the fields to add to `lym board list`. Make the once-a-minute bound allow the second read made before an offer is mailed."
  - id: F15
    severity: MEDIUM
    class: design
    origin: "lens:walkthrough"
    location: _lym/discussion/decision-record.md:188
    summary: "At `full` the module reads only the tidy report's removal list, so the scope changes, partly done notes and filed notes the report lists for the orch reach no one, and neither does the line of a tidy that timed out."
    fix: "In D8's Tidy bullet, state that after the removals the module mails the orch the report's path with what it removed, what its re-check skipped and why, and that the orch takes the rest of the report as the table gives it. State that a timeout line and a report whose list does not read go to the orch."
  - id: F16
    severity: MEDIUM
    class: design
    origin: "lens:bound-breaker"
    location: _lym/discussion/decision-record.md:189
    summary: "The tidy re-check proves neither that the named commit landed nor that the note is unchanged since the agent read it, and it reads the worktree's level, so a note that gained a finding, or one in a project at `halts`, is removed."
    fix: "In D8's Tidy bullet, have each list entry carry the note's `revised` as the agent read it, and have the module skip a note whose `revised` differs. State that `tidy-remove-note` is asked at each listed note's own level and cells. State what stands behind the commit: either the agent's reading alone, named as the bound with the board's history as the way back, or a check that the commit is on the parent branch, naming the `lym` verb that makes it. Add the changed note to the module flow test beside the Sketch and the parked note."
  - id: F17
    severity: MEDIUM
    class: design
    origin: "lens:existing-paths"
    location: _lym/discussion/decision-record.md:158
    summary: "D6's bound that a verb's refusals bind the module as they bind an agent is false: the board reads a child with no strand name as the operator, and the dobby's children carry no name or that of whoever started the dobby."
    fix: "In D6, state the caller name the module's children run under, such as its own program name set in each child's environment, and how the board and the event record judge that name, so a removal is recorded as the module's and never as the operator's. Correct the bound to what the board then refuses the module. Today's module sets its sender on the board config in `moduleBoard` in internal/beamcli/dobbyautonomy.go."
  - id: F18
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:85
    summary: "D3 removes the only Go refusal of an accept over an open BLOCKING finding, a red gate or an unreadable input, and D10 drops the operator cells that asked for it, with no bound stated and no word that the orch's authority widens."
    fix: "In D3, state what can now pass and what bounds it: `lym loom circling accept` refuses such a round for no caller, an `accept-held@full` override or an unread level included, and the bound is the orch's pane report and the arbiter's own rules at each cause. State which rule replaces the arbiter prompt's bar on accepting such a round where the cell read `held`. In D10, state that dropping an `operator` or `held` cell of a run-stop row, such as `accept-held@full: held` or `resume@halts: operator`, gives the orch a step the operator had kept, and have the notice list each one under that heading."
  - id: F19
    severity: MEDIUM
    class: design
    origin: "lens:interactions"
    location: _lym/discussion/decision-record.md:129
    summary: "D5 sends an `[operator] held` line for a `settle: operator` halt, which today is held with no line because its knock-off is already posted, so each such halt would reach Slack twice."
    fix: "In D5, drop `with its [operator] held line` and state that the run relay holds the run and posts nothing, since the halt's knock-off stands. Remove `and sends the [operator] held line` from the D5 criterion. The line belongs to the held-round case, which D3 removes."
  - id: F20
    severity: MEDIUM
    class: design
    origin: "lens:interactions"
    location: _lym/discussion/decision-record.md:118
    summary: "D4 allows `orch` on an `operator` cell at `halts`, but no one acts on it there once the module runs only at `full`, and `release-draft@halts: orch`, which brings draft offers today, goes silent."
    fix: "In D4, state for `note-to-task`, `release-draft`, `intake` and `tidy-remove-note` what an `orch` override does at `halts`, and who hands the orch the item when the module does not run. Otherwise close those cells in `AllowedOverrides`, and have D10's notice name each dropped override. Make D8's `At halts the line goes to the orch, which puts its proposals to the operator` follow the cell. In D10, state that folding `task-from-note@halts: orch` gives the orch the whole note path, where the other folded rows stay `operator` at `halts` today, or drop that cell."
  - id: F21
    severity: MEDIUM
    class: design
    origin: "lens:walkthrough"
    location: _lym/discussion/decision-record.md:113
    summary: "`task-from-note` lets the orch make tasks at `full`, and its replacement reads `module`, so a line the triage agent hands on reaches the orch with a verdict that gives it no step."
    fix: "In D4 or D6, state the instruction a handed-on or failed triage item carries, so that the mail itself gives the orch the step for that line's notes. State whether the orch may still bundle, promote or skip a note on its own at `full`, which `task-from-note` gives it today."
  - id: F22
    severity: MEDIUM
    class: design
    origin: "lens:bound-breaker"
    location: _lym/discussion/decision-record.md:43
    summary: "D1's rationale that `off` and `halts` differ in nothing is false for `queue-move`, `set-other-key` and `set-capacity`, which move from the operator to the orch on a hub carried from `off`, on one that sets no level, and on a level that does not read."
    fix: "In D1, correct the rationale and name the three rows as a widening the change makes, with its bound. In D10, have the notice name it, also for a hub whose beam.yaml sets no `beam.autonomy`, since the template default moves from `off` to `halts` and no value is rewritten there. State that an unread level answers these rows `orch` with no override read, or keep `operator` for them on an unread level."
  - id: F23
    severity: MEDIUM
    class: consistency
    origin: "lens:interactions"
    location: _lym/discussion/decision-record.md:298
    summary: "The D2, D9 flow test takes an idle stall to a knock-off, which this base never posts and which `stall-watch-fixes` builds, so the criterion cannot pass if this run lands first."
    fix: "In the D2, D9 criterion, take the idle stall through the nudge, the piecer and the chase, and check the knock-off on a kind posted today, such as a gate or a dead-driver stall. Tie an idle stall's knock-off to the case where `stall-watch-fixes` has landed."
  - id: F24
    severity: MEDIUM
    class: scope
    origin: handler
    location: _lym/discussion/decision-record.md:288
    summary: "The acceptance criteria name no review check for docs/overview.md, the config templates' comments or the autonomy, Bouncer and arbiter stencils, which state today's levels and the held verdict, and only one of the asked tests names its tier."
    fix: "Add `Review:` bullets for D1, D2, D3 and D5: docs/overview.md's autonomy prose names two levels, the run relay, the module's new part and no `held` verdict or level condition on run machinery; the comments in the beam, loom, motif and drift templates state no level condition for a key that now applies at every level; the stencils under contracts/stencils/autonomy, the Bouncer fragments and the arbiter's stencil name no `held` verdict, no `accept-held` row and the right sender; and pattern/PATTERN-autonomy-module.md, the new run relay background and pattern/PATTERN-lym-files.md name the files of each part. Name the tier of each test the criteria ask for, as the first bullet does."
  - id: F25
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:284
    summary: "D8 has the module promote and release nothing, while the entry's `Decided by the operator` section lists promote and release among the verbs the module works through; only the run's parent can settle the departure."
    fix: "The parent chooses one. Accept D8: the triage agent the module starts promotes and releases, the orch judges every other draft, and the Open risks line goes. Or keep the entry's wording: the module itself runs the promote and release verbs, and D4's `release-draft` cell at `full`, D8's release bullet and its bound name the mechanical test a draft must pass."
  - id: F26
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:281
    summary: "Open risks asks the parent whether the module chooses between a piecer and the orch, which the entry already answers: its `Decided by the operator` section makes the piecer core at every level, over the Idea."
    fix: "Drop the first Open risks line and keep D9's rationale, which cites the operator decision. Mark Q10 in the support log's Question ledger as resolved by that section of the entry."
  - id: F27
    severity: LOW
    class: consistency
    origin: "lens:interactions"
    location: _lym/discussion/decision-record.md:80
    summary: "D3's rule that the orch settles every stop at every level contradicts D4's `cancel` and `adopt` cells, which stay with the operator at `halts`."
    fix: "In D3's rule, add that a settling step D4 lists, such as giving a run up or taking one over, keeps its own cell."
  - id: F28
    severity: LOW
    class: design
    origin: "lens:bound-breaker"
    location: _lym/discussion/decision-record.md:58
    summary: "D2 says the piecer's verbs are bound only by the reach `lym tender` gives it, but `resume`, `goto` and the driver start run as `lym loom` verbs in the run's worktree, which that check does not see."
    fix: "In D2's stall chain bullet, limit the `lym tender` bound to the hold and revive verbs, and name what bounds `lym loom resume`, `lym loom goto` and `lym loom start` for a piecer, now that they open at `halts` too."
  - id: F29
    severity: LOW
    class: consistency
    origin: "lens:bound-breaker"
    location: _lym/discussion/decision-record.md:117
    summary: "D4 keeps `tidy-remove-note`'s board-policy enforcement although the module, which is Go, now takes the step after asking the table."
    fix: "In D4, name `code` as the enforcement of `tidy-remove-note` beside the new row's."
  - id: F30
    severity: LOW
    class: consistency
    origin: "lens:interactions"
    location: _lym/discussion/decision-record.md:245
    summary: "The glossary's `task` line says the autonomy module makes or promotes tasks under full autonomy, which D8 rules out, and D12 does not list it for change."
    fix: "In D12, add the `task` line of internal/heddleengine/glossary.md with the autonomy module removed from those who make or promote a task. Should the parent settle F25 the other way, keep the line."
  - id: F31
    severity: LOW
    class: consistency
    origin: "lens:existing-paths"
    location: _lym/discussion/decision-record.md:220
    summary: "A line an older binary stamped `; autonomy: off` is no longer stripped in a forward file, since the strip matches only the table's levels."
    fix: "In D10's last bullet, add that the run relay's strip of a line's level stamp still takes `off`, beside the stored stamps `ReadStampedLevel` reads."
---

Round 1 of the Discussion review of `autonomy-full-module`.
The split into core, run relay and module follows the operator's decisions in the entry.
The record is not ready for Plan: seven decisions rest on a premise the code disproves, or open a step with no bound.

## Focus verdicts

1. **Removed rows, `halts` and hubs from `off`.**
   Not settled: the "no change" claim is false (F10, F11), and the widening for hubs at `off` is unstated (F22).
   The Slack gate is a false premise (F6).
2. **Accepts over a held round.**
   Not settled: the budget rules do overlap (F7), and the removed refusal has no stated bound (F18).
   The held round at the hard cap goes to the parent as D3 says, which holds.
3. **The board path per level and cell.**
   Not settled: the start verb has no caller bound (F3), the release reads the wrong level (F4), and overrides at `halts` have no actor (F20).
   D6 states the case of a `full` project under a `halts` worktree, and that holds.
4. **Tidy removals and the hand-over.**
   Not settled: F12, F15 and F16.
5. **The split of today's module.**
   Not settled: the takeover loses questions in flight (F1), and the held line is misplaced (F19).
   A stale run relay falling back to the orch holds.
6. **Carry-over.**
   Not settled: F5, F8 and F9.
   The hub file, `run_settings` and stored stamps at `off` hold.
7. **Open risks.**
   The module's stall choice is the writer's to settle, since the entry's operator section answers it (F26).
   Promote and release depart from that same section, so they are the parent's (F25).
   The board holds no note titled as a decision for this slug.
8. **Criteria and constraints.**
   Doc checks and test tiers are missing (F24), and one test depends on the landing order (F23).
   The tests asked for follow the broad-test rule.
   The landing order with `stall-watch-fixes` and `piecer-hold-own-run` is stated.

The three PATTERN texts are within the cap.

### [BLOCKING] The relay takeover loses questions in flight

**Location:** `_lym/discussion/decision-record.md:133`
**Issue:** The old module signed its forwards `AUTONOMY`, and creel sends a reply to the original's sender (`internal/creelengine/reply.go:50`).
An answer given after the first tick lands in a mailbox D5 no longer reads.
Creel also refuses a reply or a settle from any program but the holder (`internal/creelengine/reply.go:82`, `internal/creelengine/chase.go:328`),
and `MarkHeld` skips a message another program holds (`internal/creelengine/fallback.go:40`).
The relay therefore cannot keep a taken-over question tended, so creel moves it to the orch, which may have answered it already.
The `Offered` and `Pending` maps sit in the same record and are assigned to neither part.

### [BLOCKING] The triage record cannot carry the conclusion

**Location:** `_lym/discussion/decision-record.md:177`
**Issue:** `concludeTriageAgent` and `markTriageListed` in `internal/dobbyengine/triageagent.go` read the new and due marks, sweep flag, level, start, deadline, directory, waits and owed hand-on.
Those live in the state entry D8 removes, and `boardengine.TriageRecord` holds only the strand, the listing and the release flag.
The verb refuses only a live strand, so a record whose agent ended with a hand-on still owed is overwritten.
An agent in flight across the upgrade has no carry.

### [BLOCKING] `lym board triage start` has no caller, cell or note bound

**Location:** `_lym/discussion/decision-record.md:175`
**Issue:** `checkTaskCreation` in `internal/boardengine/taskguard.go` refuses a run's agent that makes a task, and exempts the triage strand a record names.
With the new verb, any session can start that strand over notes of its choice, its own included, and at `halts` too.
The dobby's filters in `sweepCandidates` and `covered` run before the line, so the verb bypasses them.

### [BLOCKING] The triage agent's release reads the wrong level

**Location:** `_lym/discussion/decision-record.md:176`
**Issue:** `triageReleases` in `internal/dobbyengine/triage.go` asks `release-draft` for each listed note's own level and overrides, and for the bundled-fixes project.
D8's worktree-level reading opens the release for a note whose own place keeps it with the operator.
The board then accepts the write, since it judges by the record's release flag.

### [BLOCKING] Cell overrides in a beam's own file are lost

**Location:** `_lym/discussion/decision-record.md:214`
**Issue:** `LookupAutonomyCells` reads each beam's tracked `beam.yaml`, while a reinterpretation returns only the hub base file's bytes (`internal/configreg/configreg.go:117`).
`RenameWorktreeValues` handles scalar values only.
A leftover cell names no row, so it reads as unset and `note-to-task` answers `module`.
`CheckAutonomyCells` then refuses each later beam config write over that file.

### [BLOCKING] The knock-off's Slack check does not gate today's post

**Location:** `_lym/discussion/decision-record.md:59`
**Issue:** `chaseStall` in `internal/dobbyengine/knockoff.go` posts first, and reads the reach only to decide whether the orch still needs the line.
The Slack relay drops the post while the button is off, and the orch's copy is then the only word of the stall.
A build of D2 as written makes no post and names no line to the orch.

### [BLOCKING] The arbiter's budget rules do overlap

**Location:** `_lym/discussion/decision-record.md:51`
**Issue:** `RuleBudget` in `internal/arbiterstop/budget.go` opens the accept over open BLOCKING findings when the fixer report defers at least as many.
That is the round `SpentBudgetEscalates` sends on.
In `settleUndecided` and `softCapRule` in `internal/shedadapters/bouncer.go`, a budget escalation needs an open BLOCKING entry, a red gate or an unreadable input.
So the arbiter never gets the clean round D2 and its criterion describe, and the deferred case is left undecided.

### [MEDIUM] Dropping `drift.judge_ask_parent` has no mechanism

**Location:** `_lym/discussion/decision-record.md:217`
**Issue:** The key lives in the drift module's file, which a beam or profiles `Rewrite` never receives.
Entries' `run_settings` are rewritten on every walk with no marker (`internal/hubreconcile/walk.go:557`), which would keep deleting a later, deliberate `false`.

### [MEDIUM] Local layers were not carried on every walk

**Location:** `_lym/discussion/decision-record.md:212`
**Issue:** `carryAutonomyLevels` runs once per machine behind a marker (`internal/hubreconcile/reinterpret.go:201`).
`carryAutonomyRenames` passes over the prime's local file and only flags it.

### [MEDIUM] A hub at `halts` does see a change

**Location:** `_lym/discussion/decision-record.md:74`
**Issue:** `orch-wake` reads `orch` at `halts` today, and the template ships `orch_wake_batched: "landing,lym-settle"` (`internal/dobbyengine/template.yaml:21`).
The record also never lists what else starts to run at `halts`.

### [MEDIUM] Two behaviours of the `drift-judge` row are dropped in silence

**Location:** `_lym/discussion/decision-record.md:64`
**Issue:** `ApplyAutonomy` in `internal/driftengine/config.go` forces `judge_interactive` off as well.
It also sets `Autonomous`, which `internal/driftengine/verify.go:871` reads to halt on an unanswered ask.

### [MEDIUM] A handed triage line has no stated outcome

**Location:** `_lym/discussion/decision-record.md:155`
**Issue:** `postTriage` marks a line's notes as seen once the post returns with no error.
If a dropped line counts as posted, its notes return only after `beam.triage_wait_h`.
If a line mailed to the orch does not count, it is handed over again on later ticks.

### [MEDIUM] The intake verb does less than the step it replaces

**Location:** `_lym/discussion/decision-record.md:184`
**Issue:** `listIntake` in `internal/dobbyengine/intake.go` leaves out failed issues, names each waiting issue once and owes triage a line.
`intakeStart` in `internal/boardcli/intakestart.go` does none of these.

### [MEDIUM] Release offers lack their facts

**Location:** `_lym/discussion/decision-record.md:167`
**Issue:** `offerDrafts` reads the raddle store's filed list, the label vocabulary and whole entries, and D6 bars the board package.
`boardengine.BriefTask`, which the listing prints, has no filed mark and no body.

### [MEDIUM] The rest of the tidy report reaches no one at `full`

**Location:** `_lym/discussion/decision-record.md:188`
**Issue:** The tidy stencil's step 4 also lists amendments, filed notes and notes left standing with why, for the orch to take up.
`settleTidy` posts the report's path at every level today.

### [MEDIUM] The tidy re-check does not guard the note's content

**Location:** `_lym/discussion/decision-record.md:189`
**Issue:** The removal now comes after the agent's reading, and board policy sends new findings into existing notes.
A note changed in between is removed with its new content.
Nothing checks the named commit, and the record does not say the agent's word is the bound.

### [MEDIUM] The module's children carry no stated name

**Location:** `_lym/discussion/decision-record.md:158`
**Issue:** `isOperatorOrOrchSession` in `internal/boardengine/taskguard.go` reads an empty strand name as the operator, and `ActorFromEnv` in `internal/hubevents/event.go` records it so.
`spawnDetached` in `internal/dobbyengine/start.go` sets no environment, so the dobby inherits its starter's.

### [MEDIUM] The removed accept refusal has no stated bound

**Location:** `_lym/discussion/decision-record.md:85`
**Issue:** `acceptHeld` in `internal/loomcli/circling.go` refuses an accept over a held round under an override, an unread place or an unread level.
With `held` gone no caller is refused, and D10 drops the cells by which an operator asked for that.

### [MEDIUM] The held line doubles the knock-off

**Location:** `_lym/discussion/decision-record.md:129`
**Issue:** `holdHeldRound` in `internal/autonomyengine/held.go` posts nothing more for a `settle: operator` halt.
It owes the line only for an escalated round that reads as held.

### [MEDIUM] `orch` overrides at `halts` have no actor

**Location:** `_lym/discussion/decision-record.md:118`
**Issue:** Today's module runs at every level and offers drafts wherever the cell reads `orch`.
D6 stops it at `halts`, and D8 sends every `halts` line to the operator whatever the cell says.

### [MEDIUM] A handed-on triage line gives the orch no step

**Location:** `_lym/discussion/decision-record.md:113`
**Issue:** D6 has each mail carry the row and its verdict, which here reads `module`.
`role-triage.md` has the orch make tasks only where a row or the mail's instruction gives it the step.

### [MEDIUM] `off` and `halts` differ in three rows

**Location:** `_lym/discussion/decision-record.md:43`
**Issue:** `internal/stopclass/actions.go` ships `queue-move`, `set-other-key` and `set-capacity` as `operator` at `off` and on an unread level, and as `orch` at `halts`.
A hub that sets no level is at `off` by the template, and gets no notice because no value is rewritten.

### [MEDIUM] The stall flow test depends on another task

**Location:** `_lym/discussion/decision-record.md:298`
**Issue:** `chaseStall` never posts an idle or row-overrun stall, and the entry `stall-watch-fixes` changes that.
Constraints allows either landing order.

### [MEDIUM] Doc statements and test tiers are missing from the criteria

**Location:** `_lym/discussion/decision-record.md:288`
**Issue:** `docs/overview.md` describes three levels and the module's relay part at length.
The templates' comments say which level reads a key, and the autonomy, Bouncer and arbiter stencils name the held verdict or the module as the starter.
The discussion spec asks for each such statement as a `Review:` bullet, and for each test's tier.

### [MEDIUM] Promote and release depart from an operator decision

**Location:** `_lym/discussion/decision-record.md:284`
**Issue:** The entry's `Decided by the operator` section names "starting the triage agent, promote and release" among the module's verbs.
D8 says the module promotes nothing and releases nothing itself, and the record flags it for the parent.

### [LOW] The stall question is already answered

**Location:** `_lym/discussion/decision-record.md:281`
**Issue:** The entry's operator section has the piecer run whatever the level, and the conflicting line stands in its Idea.

### [LOW] The one rule overreaches two cells

**Location:** `_lym/discussion/decision-record.md:80`
**Issue:** `cancel` and `adopt` are ways to settle a stop, and D4 leaves both with the operator at `halts`.

### [LOW] The piecer's stated bound covers only some of its verbs

**Location:** `_lym/discussion/decision-record.md:58`
**Issue:** In `internal/dobbyengine/piecer.go`, `resume`, `goto` and the driver start are `lym loom` commands in the run's worktree.

### [LOW] `tidy-remove-note` is enforced by code after the change

**Location:** `_lym/discussion/decision-record.md:117`
**Issue:** `enforcedByCode` in `internal/stopclass/actions.go` is the value for a row whose cells Go acts on after asking `Decide`.

### [LOW] The glossary's `task` line contradicts D8

**Location:** `_lym/discussion/decision-record.md:245`
**Issue:** `internal/heddleengine/glossary.md:13` names the autonomy module among those who make or promote a task.

### [LOW] An old `off` stamp stays in forwarded lines

**Location:** `_lym/discussion/decision-record.md:220`
**Issue:** `stripStamp` in `internal/autonomyengine/forward.go` strips only the levels `stopclass.Levels()` returns.

## Rejected

- The claim in two lens reports that the run relay keeps a taken-over question tended for good: `MarkHeld` skips a message another program holds, so creel does move it. F1 states the corrected effect.
- BLOCKING severity for the intake gap: it costs repeated agents and a missing notice, and no wrong write follows, so F13 is MEDIUM.
- BLOCKING severity for the `drift.judge_ask_parent` mechanism: the loss is one setting, and D2's new default already gives today's behaviour, so F8 is MEDIUM.
- `off` in the prime's local file as a finding of its own: it is part of F9.
