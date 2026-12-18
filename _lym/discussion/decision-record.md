## Goal

The run relay as its own core package, with the user note for an operator-only step

Takes: run-machinery-core's halt classing and whole way forward, and board-triage-start-verb's lym board release-offers and offers kept by revised. Code facts: every file of internal/autonomyengine but release.go belongs to the relay and moves by git mv; orchroute/runpost.go, creelcli/daemon.go, orchcli/notify.go, beamcli/dobbyautonomy.go and shuttleparity/producers_test.go name its symbols; agentname.FormatScopedProgram takes RELAY with no new code; a scoped RELAY name reads as a run agent's to boardengine.IsRunAgentSession today, so the note's admission goes in internal/boardengine/taskguard.go and covers every board write verb.
Delivers: D5 whole: internal/relayengine at every level signed RELAY, routing, fallback and tended mark, the takeover of the old record and of the AUTONOMY mailbox, and the removal of the old autonomy/tick.json. D3's relay steps: the hold's reason naming the step, one user note per halt, the board's admission of the relay's name for a user note only, and the note-closing command in the knock-off, which run-machinery-core left out. D6's frame: internal/autonomyengine rebuilt as the module the dobby runs only at full, read each tick, acting through lym children under the unscoped AUTONOMY name, with its own creel client, its cache and its pinned import set; in this part it carries one step, the release offers. D7's once-a-tick call for the release offers with the minute's bound and the read of each draft before its mail. The takeover hands Offered and Pending to the module's cache, and converts an entry a build older than board-triage-start-verb left. Lines for triage, intake and tidy still go to the orch through the relay until autonomy-board-module. D11's role text on the run relay's mail beside the module's, and the glossary lines for the run relay and the answerer.
Exports: relayengine's hand-over of a line, its tick and its tick record, called by internal/beamcli, internal/orchroute and internal/creelcli in this part; the rebuilt module's per-tick call, made by the dobby's wiring in internal/beamcli in this part; lymdirs' relay directory name, read by internal/relayengine in this part.

## Scope

The part changes these packages:

- internal/relayengine (about 560 changed lines)
- internal/autonomyengine (about 300 changed lines)
- internal/beamcli (about 170 changed lines)
- internal/orchroute (about 35 changed lines)
- internal/creelcli (about 30 changed lines)
- internal/orchcli (about 15 changed lines)
- internal/lymdirs (about 5 changed lines)
- internal/boardengine (about 120 changed lines)
- internal/shuttleparity (about 5 changed lines)
- internal/dobbyengine (about 130 changed lines)
- contracts/orchrole (about 30 changed lines)
- contracts/stencils (about 35 changed lines)
- internal/heddleengine (about 10 changed lines)
- pattern (about 60 changed lines)
- docs (about 40 changed lines)

## Decisions

### D3 — The orch settles a run's stops as one rule

The rows `resume`, `decision-add`, `design-question`, `accept-clean`, `accept-held`, `scope-note`, `hold` and `promote-sketch`
go from the table, and with `raddle-proposal` (D2) they become one rule of `contracts/orchrole/orch-role.md`.
The rule: the orch settles every stop of a run it parents in the operator's place, at every level;
a settling step D4 lists, such as giving a run up or taking one over, keeps its own cell.
It reports in its pane each accept over an open BLOCKING finding, a red gate or an unreadable input,
and each hold, with the stop and its reason.
A round still held at the hard cap after its extra round goes to the run's parent, as a held round past its budget does.
A halt stamped `settle: operator` is no stop the orch settles: the run relay holds the run for the operator (D5).

A run waiting on an operator-only step reaches the operator by Slack and on the board, never only through the orch.
Such a step is one the operator's terminal or hands must take, such as `lym tenter approve`;
its halt is of class `operator-step` (`stopclass.ClassOperatorStep`), which `stopclass.Settle` stamps `settle: operator`.

- A launch tenter refuses for want of the operator's approval halts its run as class `operator-step`.
  The carrier is a new refusal kind, `shedengine.RefusalOperatorApproval` (new), beside `RefusalPause` in `internal/shedengine/refusal.go`.
  `refusedStart` in `internal/shuttleengine/tenter.go`, which builds the refusal naming `lym tenter approve`, marks its error with it through `shedengine.MarkRefusal`.
  The socket probe's refusal and a refusal in the prime name no approval and take no mark.
  The failed launch reaches the driver as a failed stop:
  the producer's error is persisted by `persistFailed` with `RefusalOf` of the error, into the status's `refusal` field (`internal/shedengine/run.go`).
  The driver's `Stop` gains a `Refusal` field, read from that field in `stopFromStatus`
  and from a `refusal` key the step's error envelope adds beside `transient` (`stepErrFields` in `internal/shedverbs/step.go`).
  `classOf` in `internal/sheddriver/stopidentity.go` classes a stop carrying the kind `operator-step`, after its hand-over and `lymClassOf` cases;
  `decideDrive` in `internal/sheddriver/driverules.go` hands it back ahead of its hand-over and tackler rules, since no re-step, newer build or tackler gives the approval.
  Today such a stop reads as a failed `producer` stop with no transient class, so it goes to the tackler and `classOf` gives it `unnamed`;
  `classOf` gives `operator-step` only to an awaiting stop that awaits the operator.
  The kind is no transient class: a transient class is one a re-step can clear,
  the loop re-steps once every transient class its driver does not settle,
  and callers of `shedtransient.Class` read any class as a failure to retry.
- On such a halt the run relay holds the run with `lym tender pause <slug> --hold <reason>`, the reason naming the step,
  as it holds a `settle: operator` halt today.
  The pause record keeps the reason on the run's entry, and only a resume naming the slug lifts it.
- The run relay files one user note per halt with `lym board upsert`:
  a note carrying the board's built-in `user` type label, which `boardengine.UserType` names,
  whose body names the run, the step and the exact commands from the halt's way forward, its `why` naming the run and the halt.
  The note's slug is built from the run's slug and the halt's key,
  and the run relay reads it with `lym board get` first, so a note already standing for the same run and halt is not filed again.
  The run relay runs both verbs as children through `selfexec.LymBinary` and `internal/runproc`, under its own program name.
- The Slack post is the halt's knock-off, which D2 posts at every level.
  Today `knockOffHaltLine` in `internal/dobbyengine/knockoff.go` ends in the fixed way forward `reply here with how to settle it`
  and adds the child's error cut to `runNoticeErrorMax`, 200 characters, while `refusedStart` puts the approve command after tenter's output,
  so the post names no command.
  The change has the knock-off of a halt of class `operator-step` carry its way forward whole and uncut, in place of the fixed way forward:
  the text after the last `way forward:` of `ChildReading.Error`, the child status's error,
  followed by the commands the last bullet names for closing the user note, lifting the hold and resuming the run.
  The run relay reads the way forward from the same child status error for the user note.
  The hold does not keep the post back.
  `lym tender pause <slug> --hold` writes the pause record entry and the run's pause intent on its batten status,
  and neither sets batten's state nor its `pause_requested`;
  so batten's state stays as it was, `knockOffs` does not take its `paused` branch,
  and `knockOffRun` posts the halt outside its `pause.Covered` branch.
  While no Slack reach stands, the user note is the step's one channel to the operator.
- The pause record's cover keeps the stall chain off the held run (D2), and the dobby's other runs and the board work go on.
- The operator takes the step, closes the user note done, lifts the hold with `lym tender resume <slug>`
  and resumes the run with `lym loom resume` in the run's worktree; the note and the knock-off name all four commands.

Bound: the run relay writes the board only through that `lym board upsert` of a `user` note.
`lym board upsert` admits the run relay's name for a note carrying the `user` type label only, and refuses it every other write.
It runs at every level, as run machinery does (D2).
Rationale: the parent's added entry on operator-only steps has such a step reach the operator by Slack and a user note at `full`,
and run machinery takes no level branch;
at `halts` the post and the note reach an operator who is present, and the hold stands as D5 has it today.

Every `accept-held` branch in Go goes, and `held` leaves the verdict set.
With it goes the only Go refusal of an accept over an open BLOCKING finding, a red gate or an unreadable input:
`lym loom circling accept` refuses such a round for no caller, an `accept-held@full` override or an unread level included.
The bound is the orch's pane report and the arbiter's own rules at each cause:
the budget rule of D2, the hard cap's hand-on to the parent, and the ruling of decision findings.
In the arbiter's prompt, D2's budget rule replaces the bar on accepting such a round where the cell read `held`.
Rationale: the operator decided that the orch settles a run's stops as one rule in place of the run-level rows,
and with `off` gone each of those rows is `orch` at every level.

### D5 — The run relay is core

The run relay is the part of each dobby that takes a run's posts to its parent orch and the dobby's own lines for the orch,
bar the lines the dobby hands the autonomy module (D7).
It runs at every level, in-process in the dobby, and mails the orch signed `<shortname>:RELAY` or `<shortname>:<slug>:RELAY`,
a program `internal/agentname` names.
It is today's `internal/autonomyengine` less the release offers, moved to `internal/relayengine` (new):
forward files, the relay record, the answerer, the hold of a run on a `settle: operator` halt,
the drop of a stale review escalation or halt line, and the held-turn batching.
On a `settle: operator` halt the run relay holds the run and posts nothing, since the halt's knock-off stands;
on one of class `operator-step` it also files the user note D3 gives.
`internal/orchroute` and creel's parent resolution route a run's post to the run relay while its tick record is fresh,
and straight to the orch when it is stale; creel's fallback sweep and its tended mark follow the run relay.
At its first tick after the upgrade, the run relay takes over the relay record from the old module directory,
with its forwarded questions, answerers in flight and held halts.
The record's `Offered` and `Pending` maps go to the autonomy module's cache, converted to the comparison D8 gives an offer:
at the takeover each slug of `Offered` is recorded as offered at the `revised` values the first `release-offers` read gives it,
and each `Pending` entry keeps its wait's start with those values.
So the module offers no standing draft again.
Bound: a draft changed between the old module's last tick and that first read is not offered again until its next change.
The run relay moves the maps at its first tick at every level, while that first read waits until the module runs,
so on a hub at `halts` at the upgrade the bound lasts until the module first runs.
At the takeover the run relay removes the old `autonomy/tick.json`,
since `orchroute` reads it as fresh until `StaleAfter` has passed and an older binary would route a post there meanwhile.
Creel sends a reply to the original's sender, and lets only the holder answer, settle or mark a message,
so the run relay keeps a creel client signed `AUTONOMY` beside its own while the taken-over record holds an entry.
It reads the `AUTONOMY` mailbox once at the takeover, even when the taken-over record holds no entry, so a post already waiting is handled then,
and on every tick after that while an entry stands.
It reads the whole mailbox, since `GoClient.ReadAll` in `internal/creelcli/goclient.go` acknowledges all unread mail together.
It acts only on replies to taken-over originals and on run posts:
it handles each as its own, and answers, settles and marks the taken-over originals under that name.
It logs and drops the rest, which the module never reads.
A taken-over held halt that rests on an escalated round and still owes its hold or line is sent to the orch unrelayed, as a stale run relay sends its items,
since D3 removes the held-round reading it would be judged by and makes it a stop the orch settles.
The autonomy module writes no tick record at the old path `autonomy/tick.json`, since an older binary's `orchroute` reads it as a live relay;
with none written, an older binary sends a run's post straight to the orch, and no new run post reaches the mailbox after the takeover.
Bound: the run relay acts only on the item kinds it takes today and the user note D3 adds;
a stale run relay sends every item to the orch unrelayed.
Rationale: the answerer and the hold are run machinery, so they run at every level,
and the run relay is what lets a question reach the answerer before the orch.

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
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity BLOCKING, open in rounds 1)
  - F4 (class decision, severity MEDIUM, open in rounds 1)
  - lym-children-not-registered-in-runproc (class decision, severity MEDIUM, open in rounds 1)
  - missing-tier1-dobby-flow-test-operator-step (class scope, severity MEDIUM, open in rounds 1)
  - operator-step-halt-loses-user-note-on-unread-status (class design, severity MEDIUM, open in rounds 1)
  - pattern-entries-cut-for-headroom (class decision, severity BLOCKING, open in rounds 1)
  - takeover-skips-autonomy-mailbox-without-old-record (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D5: a tier1 run relay flow test at `halts` checks a run's question goes to an answerer,
  a `settle: operator` halt holds the run,
  a stale tick record sends a post straight to the orch,
  and a relay record and an `AUTONOMY` mailbox post left by the old module are taken over,
  with a reply to a taken-over forward that arrives after the first tick answered under `AUTONOMY`.
  The D6, D7, D8 module flow test takes over a draft the old module had already offered, and offers it no second time.
- D3: a row of the tier0 `internal/sheddriver` test of `classOf` builds a failed `producer` `Stop` whose `Refusal` field is `shedengine.RefusalOperatorApproval` (new),
  and checks it is classed `operator-step` and handed back; a row with the same error text and an empty `Refusal`, as a socket probe's refusal leaves, is not.
  A row of the `internal/shuttleengine` test that drives `checkStart` checks the approval refusal's error carries the kind and the socket probe's does not.
  One tier1 `internal/dobbyengine` flow test at `full` takes a halt stamped `class: operator-step; settle: operator`, with the run's hold already in place,
  and checks the knock-off post and the `user` note name the commands of the way forward whole,
  the run reads as held with the step as its hold's reason, and no nudge, piecer start or chase fires over it.
  A second relay tick files no second note.
- D6: a tier0 test pins the module package's import set.
- Review: D3, D5: the stencils under `contracts/stencils/autonomy`, the Bouncer fragments and the arbiter's stencil
  name no `held` verdict, no `accept-held` row and the right sender.
- Review: D5, D6: `pattern/PATTERN-autonomy-module.md`, the new run relay background and `pattern/PATTERN-lym-files.md` name the files of each part.
- Review: D11: the role files and the board-policy skill name `note-to-task`, the run relay's mail and no removed row, and restate no cell.

## PATTERN changes

- `PATTERN-autonomy-module` — changes: Doing full autonomy's board work: only the autonomy module, run by the dobby at `full`, through `lym` verbs as children and its own creel mail to the orch; run machinery and the run relay run at every level, outside it.
- `PATTERN-run-relay` — adds: Bringing a run's post or a dobby line the autonomy module does not take to the orch: only the run relay, at every level, signed `RELAY`; with its tick record stale the item goes straight to the orch; the orch's prompt is the same at every level.

## Rulings

<!-- lym:ruling arbiter-r1-1af9d0 -->
- Ruled by arbiter on 2026-12-18, on finding F1, at round 1 at Code-Bouncer of run run-relay-split: Keep commit 8e72ea30e's shortened texts of PATTERN-code-conventions, PATTERN-fabric-core, PATTERN-run-fsm and PATTERN-hub-events. The declared entries forced the cut past the headroom line, the pattern-headroom way forward with the scope closed is shortening other entries, and each dropped clause stands as a Rule line in its background.
<!-- /lym:ruling arbiter-r1-1af9d0 -->

<!-- lym:ruling arbiter-r1-11a852 -->
- Ruled by arbiter on 2026-12-18, on finding F4, at round 1 at Code-Bouncer of run run-relay-split: Keep runLymVerbAs's lym children unregistered in internal/runproc. D3's and D6's runproc clause reaches only as far as PATTERN-child-processes' run-owner rule, which covers detached or long-lived processes of a run. These are the dobby's waited, time-bounded children, and runproc's End already reaches them below the dobby's own record.
<!-- /lym:ruling arbiter-r1-11a852 -->
