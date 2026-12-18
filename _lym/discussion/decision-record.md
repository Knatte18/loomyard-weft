## Goal

The autonomy module carries triage, intake and tidy removals through lym verbs

Takes: run-relay-split's module frame, which runs only at full and carries the release offers, the run relay that takes every line the module does not, and board-triage-start-verb's lym board triage start and its record. Code facts: the triage and sweep lines are in internal/dobbyengine/triage.go, the intake step and its memory in intake.go, and the tidy conclusion in tidy.go (settleTidy, tidyRemovesNotes); the intake verb is internal/boardcli/intakestart.go; the board has no admission by program name but the one run-relay-split adds for the relay.
Delivers: D6's rest: stopclass.Decide per item and its three verdicts, stopclass.OperatorReach, the instructions that put an item to the operator by user note and keyless knock-off, dropped and failed verbs, and the board's admission of the module's name for its own steps only. D7's rest: the in-process hand-over of triage and sweep lines, a triage agent's conclusion, a tidy report and an intake conclusion, with its outcomes and the triage memory; the split of a line by each note's verdict; the Decision title check; sweep lines only while the module runs; and the intake timer in place of the dobby's timed step. D8's rest: the module runs lym board triage start in place of the dobby's own step and takes the hand-on while it runs, the intake verb's left-out issues and the issue memory moved to the module's cache, and the tidy report's removal list with the re-check before each removal. D11's Knock-offs rule in orch-role.md. D12 whole, with the lines earlier parts already corrected checked against it. The docs on the split's work as a whole: the autonomy prose of docs/overview.md.
Exports: The module's hand-over of a line and its outcome, called by the dobby's tick through internal/beamcli in this part; stopclass.OperatorReach, called by internal/autonomyengine and by the run relay's operator instruction in this part; the leave-out list of lym board intake start, passed by internal/autonomyengine in this part.

## Scope

The part changes these packages:

- internal/autonomyengine (about 800 changed lines)
- internal/dobbyengine (about 560 changed lines)
- internal/beamcli (about 140 changed lines)
- internal/boardcli (about 150 changed lines)
- internal/boardengine (about 80 changed lines)
- contracts/orchrole (about 30 changed lines)
- contracts/stencils (about 30 changed lines)
- internal/heddleengine (about 15 changed lines)
- pattern (about 10 changed lines)
- docs (about 40 changed lines)

## Decisions

### D6 — The autonomy module

The autonomy module is a plain Go module in `internal/autonomyengine`, rebuilt for the board path alone.
The dobby builds it always and runs it only while `stopclass` says the dobby's worktree's level runs the module, read each tick,
so a level change takes effect at the next tick with no restart.
The module acts only by running `lym` verbs as child processes, through `selfexec.LymBinary` and `internal/runproc`.
Each child runs under the module's unscoped program name, `<shortname>:AUTONOMY`, set in its environment as the caller's strand name,
never the scoped `<shortname>:<slug>:AUTONOMY`, which the board would read as a run agent's,
in place of whatever name the dobby inherited from the session that started it.
The event record names the module as each write's actor, never the operator.
The board reads that name as no run agent, no orch and not the operator.
It mails the orch through a creel client scoped to its own program, signed `<shortname>:AUTONOMY` or `<shortname>:<slug>:AUTONOMY`,
each mail naming a forward file whose instruction carries the row and its verdict.
A module mail asks for no reply: its instruction has the orch act through verbs, and the module reads no mail.
It imports no board, dobby, shuttle, creel-engine or tender package; a test pins its import set.
It asks `stopclass.Decide` per item, at the level of the item's entry, and acts by the verdict:

- `module`: it takes the step through its verbs.
- `orch`: on `release-draft` it offers the orch the draft (D8); on any other row it mails the orch the item to take.
- `operator`: it mails the orch the item with the instruction to put it to the operator.
  The intake timer is the exception: on `operator` it does nothing and mails no one (D7).

Every instruction to put an item to the operator names the channel `stopclass.OperatorReach` (new) answers for the item's level,
so no level compare lands outside `stopclass`.
At `full` it answers a user note on the board, filed with `lym board upsert` under the `user` type label,
and the keyless knock-off line the orch role already has for an entry's step left to the operator,
`[operator] knock-off <item slug>:`, posted with `lym creel post` to `<shortname>:SLACK`.
The user note goes one per entry; the knock-off goes one per instruction, its slug the first entry's and its body naming every entry, so a line of many notes notifies the operator once.
Both name the item and the exact commands the operator runs, and the orch's chat or pane report does not count as putting it to the operator.
The Slack relay mentions the operator on a knock-off first line, one opening `slackengine.KnockOffPrefix` or its earlier phrase, and on no other (`postMessages` in `internal/slackengine/outbound.go`),
and `creelengine.ParseKnockOffHeader` reads a keyless post with any slug word, so the post notifies the operator.
lym tracks and reminds only a knock-off about a listed run (`trackOperatorPosts` in `internal/dobbyengine/operatorposts.go`),
so such a post notifies the operator once and is never reminded; the user note is the lasting channel, and it stands until the operator closes it.
The Slack relay carries the orch's post only while its slack button is on, so while it is off the user note is the one channel.
At `halts` it answers the orch's pane, as today.
D7's instructions and D8's ways forward to put notes to the operator follow this rule.

A verb that refuses because the same work already runs, such as a triage record whose strand is live, drops the item;
its notes stay fresh and the dobby lines them again on a later tick (D7).
A triage start that leaves out every note of the line drops it too and mails nothing (D7, D8).
Any other failed verb mails the orch the item with the verb's refusal quoted.
Bound: the module writes the board only through the verbs D8 names, each with its `why`.
Those verbs admit the module's name only for the steps D8 gives it, and refuse it every write the board keeps for the operator or an orch.
An entry whose project chain sets `full` under a worktree at `halts` gets no module, and its steps wait for the operator.
Rationale: the operator decided that `full` is one plain Go module that works only through `lym` verbs and mails the orch by creel.

### D7 — How the module learns when to act

The dobby hands the module, in-process, each line it would post the orch for a step a module row covers:
a triage or sweep line, a triage agent's conclusion with its hand-ons, a board-tidy report, and an intake conclusion.
While the module does not run, the dobby sends those lines to the orch through the run relay, as today.
A triage line whose notes' `note-to-task` cell answers `module` while the module does not run gets from the run relay
the instruction to put it to the operator, since D6's bound has such steps wait for the operator.
The hand-over is a call within the dobby's tick that returns one outcome, and each outcome sets the dobby's triage memory:

- started: the triage agent runs, and the dobby marks the notes when it concludes the agent (D8);
- mailed to the orch: the dobby marks the notes at once;
- dropped because an agent runs, or a mail to the orch that failed: the notes stay fresh and the dobby lines them again on a later tick;
- dropped because the triage start left out every note: the notes stay fresh, the dobby logs the drop once per episode,
  and a later line takes only those its own filters still cover.

A dobby that restarts between the hand-over and its outcome has marked nothing, and lines the notes again.
A tidy report whose mail failed is handed over again on a later tick (D8).
The dobby makes a sweep line only while the module runs and `note-to-task` answers `module` for the note,
so no sweep line goes out at `halts`, as today.
Where `note-to-task` answers `module`, the dobby leaves a note titled `Decision for <slug>:` out of a triage line as it does out of a sweep line;
`covered` in `internal/dobbyengine/triage.go` has no title check today, only `sweepCandidates` has.
The dobby splits each level's notes by the verdict `note-to-task` gives each note under its own cell overrides,
where `postTriage` groups by level alone today,
so notes whose cell reads `operator` go on a line of their own with the instruction to put them to the operator,
through the channel D6 names for the notes' level.
The dobby also calls the module once a probe tick, for its own timers: the intake interval and the release offers.
For the release offers it reads `lym board release-offers` (D8) at most once a minute, and only while the module runs,
plus one `lym board get` of each draft just before it mails that draft's offer.
The dobby's own timed intake step goes; the module's timer replaces it.
The dobby runs the intake timer only while it schedules, with no anchor change, adopt hold or owed catch-up,
as `internal/dobbyengine/loop.go` does for `intakeStep` today.
With `intake@full: operator` the timer does nothing and mails no one, as the timer does today where the cell gives lym no step.
The module keeps its state in a never-tracked cache under its directory, as today's module does.
Rationale: the dobby already decides when each line is due, from the triage cadence and its counters,
so the module keeps no second copy of those rules and reads the board only for the one step no line announces.

### D8 — The board path the module carries

- Triage: for a triage or sweep line, the module runs `lym board triage start` (new) with the line's notes.
  The verb starts the triage agent the dobby starts today.
  The prompt's writes and the record's release flag are read at each listed note's own level and cell overrides,
  the release as D4 states.
  The verb's payload carries the notes with their new and due marks, the sweep flag and the line's level.
  It writes a triage record, as `lym board intake start` writes the intake record, which carries those,
  the strand's GUID and name, the start time, the deadline, the attempt directory, the release flag, each note's waits,
  the owed hand-on once the agent ended, the mark that the hand-on was mailed and the mark that the record ended.
  It refuses while any triage record stands unconcluded, not only while its strand is live, so an owed hand-on is never overwritten,
  and on any machine but the worktree's owner machine.
  Only a refusal over a record whose strand is live drops the line (D6);
  one over a record whose strand has ended is a failed verb, and its line goes to the orch with the refusal quoted.
  The record has an end:
  - Past its deadline, moved out by usage-limit waits as today, the dobby ends the agent, owes the line's hand-on and has it mailed once:
    by the module's hand-over while the module runs, by the run relay while it does not.
    Once the hand-over answers mailed to the orch, or the run relay's mail is out,
    the notes enter the triage memory and the record is removed, so the next line starts an agent.
  - A conclusion step that fails is tried again on later ticks and logged once per episode.
    A hand-on already mailed is marked on the record, so no retry or restart mails it twice.
    A report that does not read waits for the deadline, since it may be caught mid-write.
  - An agent an older build left in the state record's triage-agent entry is concluded from that entry alone,
    and the bare record beside it goes with it.
    A record with no such entry that does not decode, or lacks the deadline or the attempt directory, is removed with no mail;
    a crash of an older build can leave one, and its notes were never marked and stay fresh.
    Today `startTriageAgent` in `internal/dobbyengine/triageagent.go` removes such a record at the next start.
  - The dobby marks the record ended before it stops the strand,
    and `checkTriageStrand` in `internal/boardengine/triageguard.go` refuses the strand's writes from then on.
    Today `endTriageAgent` removes the record for the same end, so a strand whose stop failed can write nothing.

  Its bound:
  it refuses a run agent's session, as `boardengine.IsRunAgentSession` judges it;
  it refuses where the worktree's own level does not run the module,
  so an orch at `halts` cannot start the agent over the notes of a project at `full`,
  and its way forward is to put the notes to the operator, as D7's run relay instruction says;
  and it reads each listed note again and leaves out each one whose `note-to-task` cell, at the note's own level and cell overrides,
  answers no `module`, or that is no open note under the worktree's beam, is a Sketch, is parked,
  carries outsider text or `triage_skip`, is a feature note the operator keeps, or is titled `Decision for <slug>:`.
  It names the notes it left out in its output, writes only the others into the triage record and starts the agent over them.
  It refuses only when no note is left, as under a worktree at `full` where every listed note's own cell fails, such as a project at `halts`;
  that refusal's way forward is for the operator to take the notes to tasks by hand,
  and for an orch to put them to the operator through the channel D6 names for the notes' level.
  A module line with no note left is dropped and not mailed to the orch, since the next board read no longer covers those notes.
  Within that bound, a caller can start the agent over notes the dobby's own line would have left out, such as notes a live run already covers;
  the agent's prompt and the board's refusals bound what it writes from them.
  The dobby concludes the agent from that record, moves the line's notes into its triage memory and keeps them off later lines while the agent lives,
  and keeps no triage agent entry of its own.
  At `halts` the line goes to the orch with the instruction the `note-to-task` cell gives, which is to put it to the operator.
- Release: the triage agent releases the tasks it makes (D4).
  The module offers the orch every other releasable draft, as today's module does, and the orch releases or leaves it.
  The module learns the drafts from `lym board release-offers` (new), a read-only verb that writes nothing.
  It prints each draft today's `planOffers` and `offerDrafts` in `internal/autonomyengine/release.go` would offer:
  from the drafts the raddle store lists as filed, the type and module labels, the project bundled fixes go to and the wait graph.
  An offer compares `revised`, which stands in for today's digest as the change that offers a draft again:
  the `revised` of the draft, and for a project's offer the `revised` of the project and of each draft member,
  since `offerFingerprint` in `internal/autonomyengine/release.go` digests all of them.
  `lym board release-offers` prints each of those.
- Intake: once each `beam.intake_interval_min`, the prime's module runs `lym board intake start`,
  and mails the orch the intake conclusion's line.
  The dobby's memory of failed issues and of waiting issues already named moves to the module's cache.
  The verb takes a list of issues to leave out.
  The module passes it each issue an earlier agent reported failed, and each waiting issue already named;
  the verb keeps a named waiting issue out only while the listing shows it untrusted.
  It keeps those out of the agent's record, so a conclusion's line names each once, as `listIntake` in `internal/dobbyengine/intake.go` does.
  The verb also prints the left-out issues a fresh listing still shows open, each marked untrusted where it is,
  since `intakeStart` in `internal/boardcli/intakestart.go` prints only the issues it takes and those waiting today.
  The module drops a failed issue from its memory only when that list lacks it,
  and a named waiting issue once that list no longer shows it untrusted.
  The conclusion handed over carries the failed and waiting issue numbers.
  When no agent starts, the module mails the orch each `waiting` issue the verb prints, once.
  The module returns to the dobby, with the hand-over's outcome, whether an intake conclusion or a listing that started no agent owes triage its line,
  and the dobby sets its owed line as today.
- Tidy: the board-tidy agent stays core and reports at every level.
  Its report carries a removal list, one entry per note with the slug, the note's `revised` as the agent read it, and the landed commit that did its work.
  At `full` the module reads the list, asks `tidy-remove-note` at each listed note's own level and cells, reads each entry again with `lym board get`,
  and removes it with `lym board remove`, its `why` naming the commit,
  only when the entry is a note and no Sketch, unparked, with no outsider text, no `recur`, and the same `revised` the agent read.
  The agent's reading alone stands behind the commit, and that is the bound: no check sees that the commit landed,
  and the board's history is the way back from a wrong removal.
  The agent's prompt keeps the rule that a partly done note is not listed.
  The module keeps in its cache, per report path, what it removed and what it skipped with why, written as each removal succeeds,
  and a report handed over again is mailed from that memory; the memory goes once the mail is out.
  After the removals the module mails the orch the report's path with what it removed, and what its re-check skipped and why;
  the orch takes the rest of the report, its scope changes, partly done notes and filed notes, as the table gives it.
  A tidy that timed out, and a report whose list does not read, go to the orch as their line,
  with the instruction to remove no note and put the report's removals to the operator.
  At `halts` the report goes to the orch.

Bound: the module promotes nothing, files no task and releases nothing itself.
The triage agent's writes are bound by its prompt and the board's refusals, as today.
Rationale: the operator decided that the module owns the board path from note to released task, intake and board tidying,
and that with the module off those steps wait for the operator.
The entry lists promote and release among the module's verbs; here the triage agent the module starts promotes and releases,
and a draft no triage agent made goes to the orch, since its dependencies and holds need a judgement Go cannot make.

### D11 — Renderers and scans

`lym beam autonomy`, `AUTONOMY.md` and the overview render the new table from `stopclass`.
The status bar's autonomy button and the hub view toggle between `halts` and `full` only.
`TestAutonomyLevels_ComparedOnlyInStopclass` drops `off` from the levels it matches and keeps every other form.
The orch's role files and the board-policy skill drop every rule that names a removed row, name `note-to-task` where they named the note rows,
and name the run relay's mail beside the module's, in the same change as the sender.
The `Knock-offs` section of `contracts/orchrole/orch-role.md` already counts the entry's step left to the operator as a knock-off's item;
it gains the rule that an item an instruction of the module or the run relay puts to the operator at `full`, a triage note, a draft or a tidy removal,
is that item, relayed as one keyless knock-off per instruction beside the user note D6 gives,
and that lym's reminder until the settling event holds only for a knock-off about a run.
Its clause that relays a knock-off the autonomy module's instruction names as a keyed line `[operator] knock-off <slug> <key>:` goes,
since the module's items carry no halt key.
Rationale: PATTERN-autonomy-table has every overview rendered from the resolved table and no prose restating a cell.

### D12 — Glossary lines

`internal/heddleengine/glossary.md` takes these lines, and `internal/heddleengine/glossary-core.md` the matching one-clause lines:

- **autonomy**: how far a worktree's or a task's orch and autonomy module act without the operator, at one of two levels, `halts` and `full`; "auto" is fine. Never: autopilot.
- **halts**: autonomy's default level: the orch settles the stops of the runs it parents, bar giving a run up or taking one over, and the board's steps wait for the operator. Never: on, true, off.
- **full autonomy**: autonomy's level `beam.autonomy: full`, which wires the autonomy module into the dobby; "full auto" and "auto full" are fine. Never: unattended mode, overnight mode, autopilot.
- **autonomy module**: the Go module the dobby runs at `full`, which carries the board path from note to released task, intake and board tidying through `lym` verbs and mails the orch, signed `<shortname>:AUTONOMY`. Never: autopilot, autonomy agent.
- **run relay**: the core part of each dobby that takes a run's posts and the dobby's lines for the orch, starts an answerer for a question, holds a run on a `settle: operator` halt, files a user note for an operator-only step and mails the orch, signed `<shortname>:RELAY`. Never: relay alone, which is the Slack relay; router; autonomy module.
- **settlement table**: the one table in lym that decides, per step and autonomy level, whether the operator, the orch or the autonomy module takes it. Never: rule book, policy.
- **answerer**: the cold agent the run relay starts for a run agent's question, which answers within the run's records or hands the question on. Never: question agent.
- **task**: an entry a run works; only the operator makes or promotes one, or, under full autonomy, the triage agent the autonomy module starts, from the notes it can build on its own. Never: card, job.

The triage agent's and the intake agent's lines name the autonomy module as their starter under full autonomy.
Rationale: the change gives `autonomy module` a new meaning and adds the run relay, which the glossary must carry.

### Added after Discussion (parent, 2026-12-16): F25: D8 stands; the module promotes and releases through the triage agent

Decision: D8 holds. The module promotes and releases no entry itself. The triage agent it starts promotes notes and releases the tasks it makes, where release-draft allows it. The module offers every other draft to the orch, which releases it or leaves it. The promote and release line under Open risks goes, and D12's task line stays as the record has it.

Rationale: The operator's list of verbs names what the full path does, not which actor runs each verb. A draft can be held by prose in its body, and a Go test cannot read that prose, so a mechanical release could start work the operator is holding. Starting the triage agent and offering drafts keeps the whole path in lym verbs.

### Added after Discussion (parent, 2026-12-16): Operator-only steps at full reach the operator, never only the orch

Decision: At full, a step only the operator can take, such as lym tenter approve, reaches the operator at once by Slack and as a user note on the board, both naming the exact commands. The run that waits on it is held with that step as its reason, so the stall watch, piecer and chase leave it alone, and other work goes on. Telling the orch in chat never counts as telling the operator.

Rationale: Operator, 2026-12-16: at full the operator is not assumed to be present. Case: area-trial-sandboxes-round-3 waited over two hours for two tenter approvals that surfaced only as a chat line to the orch, while the stall watch, piecer and chase each handed it back to the orch. The board note operator-step-wait-unseen holds the case.

### Added after Discussion (arbiter, 2026-12-16): F13: D2's deferred-round clause states the arbiter prompt's order, not RuleBudget

Decision: F13's premise is false and D2 keeps its rule: a round whose every open BLOCKING finding is deferred while the accept is closed goes to the run's parent at once, because the arbiter's budget rules in contracts/stencils/loom/loom-template-arbiter.md hand such a round on (the rule 'When every one is deferred and the accept is closed, hand on') before the rule that uses the continue, though RuleBudget in internal/arbiterstop/budget.go leaves MayContinue true there. Make two clarifying edits so the record cannot be read as a claim about RuleBudget. (1) In D2's arbiter bullet, replace the clause `a round with an unreadable input, and one whose every open BLOCKING finding is deferred while the accept is closed, go to the run's parent at once;` with `a round with an unreadable input, and one whose every open BLOCKING finding is deferred while the accept is closed, go to the run's parent at once: RuleBudget in internal/arbiterstop/budget.go closes both options only for the unreadable input and leaves the continue open over the deferred round, as its rows \`live red closes the accept at halts\` and \`deferred blocking closes the accept at full\` pin, but the arbiter's budget rules hand the deferred round on before the rule that uses the continue;`. (2) In the D2, D3 acceptance criterion, replace `that a red-gate round whose open BLOCKING findings are all deferred goes to the parent at once` with `that a red-gate round whose open BLOCKING findings are all deferred goes to the parent at once, by the arbiter's hand-on rule, while RuleBudget leaves its continue open`. Change no code rule for this.

Rationale: The round-3 review read RuleBudget alone; the round-3 fixer disputed F13 with the arbiter template's ordered budget rules, and those rules do hand the deferred, accept-closed round on before the continue rule. The record was right but cited RuleBudget next to the claim, inviting the misreading; naming both the rule's source and RuleBudget's own answer settles F13 without changing behaviour.

## Constraints

- Settings defaults, read in the templates at this worktree's base:
  `motif.discussion.interactive` is `false` in `internal/loomengine/motif.yaml`;
  `loom.raddle.auto_approve` is `false` in `internal/loomengine/template.yaml`, whose comment says `halts` and `full` hand the approval to the parent;
  `drift.judge_ask_parent` is `false` in `internal/driftengine/template.yaml`, and the `drift-judge` row forces it on at `halts` and `full`;
  `drift.judge_interactive` is `false` there, and the same row forces it off at `halts` and `full`;
  `beam.orch_wake_batched` is `"landing,lym-settle"` in `internal/dobbyengine/template.yaml`, read today only under `beam.autonomy: full`.
- `stopclass.Settle` in `internal/stopclass/stopclass.go` answers `halts` and `full` alike; its `off` case only skips the operator verdict.
- `lym creel post` signs a post with the caller's pane identity and has no flag to sign as a program (`lym creel post --help` at this base),
  so the module's mail goes through an in-process creel client scoped to its program, not through a verb.
- `lym board intake start` exists, takes no payload, writes the intake record the dobby concludes from,
  and refuses on any machine but the prime's owner (`lym board intake start --help`).
  No `lym board triage` verb exists (`lym board --help`).
- `stall-watch-fixes` reads the `knock-off` row for its second-chase post, and `piecer-hold-own-run` names the `piecer-hold` row.
  Whichever of this run and those tasks lands second carries the other's change onto its own.
  With both landed, a hub at `halts` posts a stall standing after its second chase as a knock-off, idle and row-overrun stalls included,
  and sends the orch the same line while its Slack button is off or its state does not read.
- Every PATTERN entry's rule text stays within 280 characters, the cap `MaxEntryTextChars` sets in `internal/pattern/check.go`.
- `PATTERN-autonomy-table`: no production Go file outside `internal/stopclass` compares a level, the module's wiring check included.
- `PATTERN-config-layers`: the meaning change ships as a reinterpretation run by `hubreconcile`, never a hand edit of a hub's files.
- `PATTERN-child-processes`: the module's `lym` children are logged, waited on and named through `selfexec.LymBinary`.
- `PATTERN-agent-addressing`: the run relay's and the module's senders are lym programs, named through `internal/agentname`.

## Auto-mode assumptions

- D1: `off` goes as a level; an unread level answers `orch` on the three widened rows.
- D3: the run relay carries an operator-only step at every level, and the driver classes a tenter refusal.
- D2: the arbiter accepts a round past its budget whose open BLOCKING findings are all deferred, at every level;
  `drift.judge_ask_parent` defaults to `true`; an unanswered judge's ask halts the run at every level; the knock-off posts at every level.
- D4: no `orch` override on a `halts` cell of the module's rows.
- D5, D6: the run relay is a new core package and sender; the autonomy module keeps its name and package.
- D7: the module takes its input in-process from the dobby.
- D8: the board-tidy agent stays core, the module acts only on its removal list, and the agent's reading is the bound on the commit.
- D9: the stall chain is wholly core.
- D10: the prime's local file is flagged, not rewritten.

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - triage-lines-routed-to-ancestor-orch (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D6, D7, D8: one tier1 module flow test at `full` hands a triage line, an intake tick, a tidy report with a removal list and a releasable draft.
  It checks that the module ran `lym board triage start`, `lym board intake start`, `lym board release-offers`, `lym board get`
  and `lym board remove` as children,
  skipped a listed Sketch, a parked note and a note whose `revised` changed, offered the draft to the orch, and mailed the hand-ons signed as the module.
  A second triage line while the agent lives is dropped, and its notes are lined again once the agent ends.
  An intake issue an earlier agent reported failed is left out, and so again in a second interval in which it is still open;
  a waiting issue is mailed once.
  A triage line holding a decision-titled note starts the agent over its other notes,
  and a note under `note-to-task@full: operator` reaches the orch on a line of its own with the operator instruction.
  At `halts` the same lines reach the orch and no child runs.
- Review: D6: `contracts/orchrole/orch-role.md` states that at `full` the orch puts an item to the operator by a user note
  and a keyless knock-off line `[operator] knock-off <item slug>:` posted with `lym creel post` to `<shortname>:SLACK`,
  and that its chat does not count.
- Review: D11: the role files and the board-policy skill name `note-to-task`, the run relay's mail and no removed row, and restate no cell.
- Review: D12: the glossary and core glossary carry the lines D12 gives.
- Review: D1, D2, D3, D5: `docs/overview.md`'s autonomy prose names two levels, the run relay and the module's new part,
  and no `held` verdict or level condition on run machinery.

## Rulings

<!-- lym:ruling arbiter-r1-8107bd -->
- Ruled by arbiter on 2026-12-18, on finding F2, at round 1 at Code-Bouncer of run autonomy-board-module: Option (a). While the module runs, it mails triage, sweep and triage-conclusion lines only to the worktree's own orch. Add a Deps seam to internal/autonomyengine, such as LineOrch func() (string, bool), use it in mailOutcome for those kinds, and wire it in dobbyAutonomyModule to ownLiveOrchStrand(worktree). A mail that fails because that orch is not live keeps the notes fresh (D7). Release offers, intake and tidy mail keep the nearest live orch. docs/overview.md:1168 and internal/beamcli/doc.go:39 stay as they are, and a test pins the own-orch routing.
<!-- /lym:ruling arbiter-r1-8107bd -->
