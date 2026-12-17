# Make full autonomy a module that works through lym verbs

## Goal

Every mechanism of a run runs at every autonomy level, under its own settings and with no level branch.
The settlement table answers only who takes a step: the operator, the orch or the autonomy module.
`full` is one Go module, the autonomy module, which the dobby wires in at `full`.
It carries the board path from note to released task, intake and board tidying through `lym` verbs,
and mails the orch by creel when it needs orch work done.
With the module not wired in, those steps wait for the operator.
The orch settles a run's stops in the operator's place at every level, as one rule of its role.

## Scope

In:

- The level set, `beam.autonomy`'s values and the carry-over of hubs and records at `off` (D1, D10).
- Taking every run mechanism out of the table and out of every level branch (D2).
- The orch's one rule for a run's stops (D3).
- Bringing a step only the operator can take to the operator by Slack and a board user note, with its run held (D3).
- The table after the change, its verdicts and its overrides (D4).
- Splitting today's `internal/autonomyengine` into the core run relay and the autonomy module (D5, D6).
- How the module learns when to act, and the board path it carries (D7, D8).
- The stall chain's place: core, with no module part (D9).
- The renderers, the status bar, the hub view and the level-comparison scan (D11).
- The glossary lines the change settles (D12).

Out:

- The stall watch study's causes.
  Cause 1 is `step-loop-idle-stalled-unbounded`'s, causes 2, 3 and 4 are `stall-watch-fixes`', and cause 5 is `piecer-hold-own-run`'s.
  This run builds on those fixes and plans none of them (parent decision, creel #8767).
- Any new setting for a run mechanism that has none today.
- The intake, triage and board-tidy agents' own work, beyond the start path and the tidy report's removal list D8 names.

## Decisions

### D1 — Two levels: `halts` and `full`

`beam.autonomy` takes `halts` or `full`, and `halts` is the default.
The level `off` goes from `stopclass`'s level set, from `beamsetting`'s values and from the template.
A level that does not read answers the `halts` cell, and so does a refused value;
the table's separate unread verdicts go.
An unread level reads no cell override, since no level reads to key one on.
Rationale: once run machinery is core and the orch settles a run's stops at every level, `off` and `halts` differ in three rows only,
and the operator hardly ever runs at `off`.
The change widens those rows, `queue-move`, `set-other-key` and `set-capacity`:
today they read `operator` at `off` and on an unread level and `orch` at `halts`,
so they move from the operator to the orch on a hub carried from `off`, on one whose beam.yaml sets no `beam.autonomy`,
and on a level that does not read.
Bound: the orch's role still enforces all three, and the orch still reports each queue move and capacity change in its pane, as at `halts` today.
D10's notice names the widening.

### D2 — Run machinery is core

Every mechanism below runs at every level, decided by its own facts and settings, and its table row goes:

- The arbiter: `budget-accept`, `blocking-escalate`, `hard-cap-extend`, `arbiter-ruling` and `tackler-hand-back`.
  The Bouncer itself accepts a clean round past its budget, at every level, as today;
  a budget escalation reaches the arbiter only over an open BLOCKING finding, a red gate or an unreadable input.
  There the arbiter may accept a round with a green gate and readable inputs whose every open BLOCKING finding the current fixer report defers.
  Today `budget-accept` reads `lym` at `halts` and `none` at `full` in `internal/stopclass/actions.go`,
  and `RuleBudget` in `internal/arbiterstop/budget.go` closes the accept on any other verdict;
  so the accept stays as it is at `halts` and opens at `full`.
  The segment's one continue past a spent budget stays, and the arbiter's budget rules keep their order:
  a round with an unreadable input, and one whose every open BLOCKING finding is deferred while the accept is closed, go to the run's parent at once: RuleBudget in internal/arbiterstop/budget.go closes both options only for the unreadable input and leaves the continue open over the deferred round, as its rows `live red closes the accept at halts` and `deferred blocking closes the accept at full` pin, but the arbiter's budget rules hand the deferred round on before the rule that uses the continue;
  any other round goes there only once that continue is spent or refused.
  What is new at `halts` is the escalation: `blocking-escalate` reads `none` there today,
  so on a Bouncer row that does not set `blocking_escalates`,
  the Bouncer's soft-cap rule settles a round past its budget with an open BLOCKING finding;
  after the change such a round escalates to the arbiter.
  The hard cap grants its one extra round, the arbiter rules decision findings,
  and it takes a tackler's hand-back before the parent, all as at `full` today.
- `landing-rerun`: a landing halted on transient failures only is re-run.
- The stall chain: `chase`, `nudge-await`, `piecer-start` and every piecer verb row (`piecer-resume`, `piecer-respawn`,
  `piecer-nudge`, `piecer-goto`, `piecer-hold`).
  The piecer's prompt names every verb.
  A run its pause record covers, such as one held for an operator-only step (D3), gets no stall read, nudge, piecer start or chase,
  as `pause.Covered` in `internal/dobbyengine/knockoff.go` decides today.
  The reach `lym tender` gives the piecer bounds its hold and revive verbs.
  `lym loom resume`, `lym loom goto` and `lym loom start` run in the run's worktree, which the prompt names,
  and are bound by that worktree and by each verb's own refusals of a run in the wrong state; no `lym tender` check sees them.
- `knock-off`: a stall still standing after its chase is posted to Slack at every level, as at `full` today.
  The post always goes out, and while the orch's Slack button is off or its state does not read, the same line also goes to the orch.
- The run relay's steps (D5): `autonomy-route`, `answerer-start` and `held-round-hold`.
- `beam-drained` and `file-recurring`.
- `orch-wake`: `beam.orch_wake_batched` decides at every level which batchable classes wait for the batched report.
- `discussion`, `raddle-proposal` and `drift-judge`: `motif.discussion.interactive`, `loom.raddle.auto_approve`,
  `drift.judge_ask_parent` and `drift.judge_interactive` decide at every level.
  At `loom.raddle.auto_approve: false` the run's parent approves.
  `drift.judge_ask_parent`'s default becomes `true`; the other three keep theirs (Constraints).
  A judge's ask to the parent that ends unanswered halts the run with the rulings unstored, at every level,
  as the drift config's `Autonomous` rule does at `halts` and `full` today.
  The change corrects the `judge_ask_parent` comment in `internal/driftengine/template.yaml`, which says an unanswered ask leaves the rulings as written.

`stopclass.Settle`, the class table that stamps a halt's `settle:` field, drops its level parameter
and answers at every level as it answers at `halts` and `full` today; its own verdicts are no table cells.
Rationale: the operator decided that run machinery is core and stays outside any autonomy module,
so core runs both budget rules: the arbiter's accept of a round whose open BLOCKING findings are all deferred,
and the hand-on of every other escalated round once the budget rules leave it no continue.
A hub at `halts` that sets none of the keys sees these changes:

- Landings and lym settles go to the batched report instead of waking the orch at once, since `beam.orch_wake_batched` ships as `landing,lym-settle`.
- The answerer, the nudge, the piecer, the knock-off post, the landing re-run, the arbiter's rulings,
  the escalation to the arbiter of a round past its budget with an open BLOCKING finding,
  the hard cap's extra round, the tackler's hand-back and the hold on a `settle: operator` halt now run there.
- A run waiting on an operator-only step is held, and the step reaches the operator by Slack and a user note (D3).

A hub at `full` gets the arbiter's accept of a round whose open BLOCKING findings are all deferred as new.
D10's notice names both.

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

### D4 — The table answers who takes a step

The table keeps two level columns, `halts` and `full`, and three verdicts: `operator`, `orch` and `module`.
`module` means the autonomy module takes the step and mails the orch what needs the orch's judgement.
It holds these rows, `halts` then `full`:

| Row | `halts` | `full` |
| --- | --- | --- |
| `cancel` | operator | orch |
| `note-to-task` (new) | operator | module |
| `release-draft` | operator | orch |
| `feature-note` | operator | operator |
| `research-note` | operator | orch |
| `note-remove-merge` | operator | orch |
| `tidy-remove-note` | operator | module |
| `intake` | operator | module |
| `intake-by-orch`, `vet-issue` | operator, operator | orch, operator |
| `queue-move`, `set-other-key`, `set-capacity` | orch | orch |
| `project-or-wide`, `profile-triage-keys`, `set-triage-keys`, `set-hub-wide-key` | operator | orch |
| `heddle-rule`, `adopt`, `other-hub`, `orch-choice` | operator | orch |
| `profile-or-project`, `set-autonomy`, `end-review` | operator | operator |

`note-to-task` takes the place of `task-from-note`, `darn-from-triage`, `darn-from-note`, `motif-from-note`,
`triage-agent-start`, `triage-agent-darn` and `triage-agent-skip`:
the module starts the triage agent over a triage line's notes, the agent bundles them into darn or motif tasks
and skips notes with a reason, and the module mails the orch what the agent hands on.
Each such mail, and each mail of a failed triage step, carries the instruction that gives the orch the step for that line's notes:
make the tasks the hand-on names, or put the notes to the operator where the hand-on says so.
At `full` the orch bundles, promotes or skips a note of a step `note-to-task` covers only on such a mail;
a note no mail hands it waits for the module's next line.
Two rows give the orch the step on its own at `full`:
`research-note`, for promoting a research note that waits on no open entry, and `note-remove-merge`, for removing or merging notes.
Triage and sweep lines go on leaving out a research note that row gives the orch,
as `orchPromotesResearch` in `internal/dobbyengine/triage.go` decides today, so the orch finds it on its own reads of the board.
The triage agent releases the tasks it makes only where `release-draft` answers `orch` for every listed note, read at that note's own level and cell overrides,
and, for a line of several notes, for the project bundled fixes go to, as `triageReleases` in `internal/dobbyengine/triage.go` decides today;
so an `operator` cell on `release-draft` keeps every release with the operator.
A row's every cell keeps the enforcement column it has today, but `tidy-remove-note`'s becomes `code`, since the module acts on its cells (D8);
the new row's is `code`.
`stopclass.AllowedOverrides` allows `operator` and `orch` on an `operator` or `orch` cell, and `operator` on a `module` cell,
so an override can take a step from the module and give it to the operator, never give the module a step.
It allows no `orch` on the `halts` cell of `note-to-task`, `release-draft`, `intake` or `tidy-remove-note`:
the module runs only at `full`, so no one would hand the orch the item there.
The rows closed to overrides today stay closed at both levels:
`feature-note`, `profile-or-project`, `set-autonomy`, `end-review` and `vet-issue`, the rows `internal/stopclass/actions.go` marks `noOverride`.
`end-review` stays closed since PATTERN-landing ends a pull request's review only on the operator's word, whatever the run's autonomy.
Rationale: the five note rows describe one path, and the new row says who carries it end to end.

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

### D9 — The module takes no stall

The stall chain is wholly core (D2), and the module takes no stall.
Rationale: the entry's operator decisions name the piecer as core machinery that runs whatever the level,
which leaves no stall step for the module to decide.

### D10 — Carrying hubs and records across

- `off` joins the renamed autonomy values, mapped to `halts`, and `false` maps to `halts`.
  The config check refuses a layer holding `off` with the rename's way forward, as it refuses `false` today.
- One reinterpretation, registered for the beam and profiles modules and run by `hubreconcile`, rewrites `beam.autonomy: off` to `halts`.
  The hub walk renames `off` and `false` to `halts` on every walk in tracked worktree files and tasks' `run_settings`, as today.
  Its carry into local layers is new in running on every walk with no marker, so a value an older binary writes later is caught too;
  the earlier carry ran once per machine behind a marker.
  The prime's local file is not rewritten: the notice flags it with the command that sets `halts` there,
  `lym config beam --layer local --set autonomy=halts`, run in the prime.
- The reinterpretation folds `beam.autonomy_cells` entries:
  a cell on a row folded into `note-to-task` moves to `note-to-task` at its level, the strictest verdict winning, `operator` over `orch` over `module`;
  a cell whose other row or level no longer exists, or whose verdict D4 no longer allows, goes.
  So `task-from-note@halts: orch` goes, since D4 allows no `orch` on that cell.
  Of the folded rows only `task-from-note` takes an override today.
  The fold and the drop also run on each walked worktree's tracked beam.yaml, on every walk, committed with that worktree's reconcile,
  beside the value rename `RenameWorktreeValues` does today.
  A cell of a removed row, of the level `off`, or with a verdict D4 no longer allows, that a file still holds,
  a local layer included, is skipped and blocks no config write,
  as `removedAutonomyRows` in `internal/dobbyengine/autonomycells.go` does for a dropped row.
- An explicit `drift.judge_ask_parent: false` goes from every place that holds one, since only `off` read it.
  Each place is carried once, since the key is live at both levels afterwards and a `false` set later is a choice to keep:
  - the hub base file, by a reinterpretation registered on the drift module, behind one marker per change;
  - the profile blocks, by one registered on the profiles module, behind one marker per change;
  - entries' `run_settings`, by a carry behind one marker per change;
  - each worktree's tracked drift.yaml, by a carry with a marker of its own per worktree:
    the walk drops the key from that file once and commits the drop together with a tracked marker in that worktree's records,
    so a worktree skipped mid-merge is carried on a later walk, another machine's walk drops no `false` set since,
    and a pair forked later inherits the marker;
    a worktree made after the change is made with the marker in its records, so a `false` set there before its first walk stays;
  - each worktree's local layer, once per machine, behind a marker beside the build stamp,
    as `carryAutonomyLevels` in `internal/hubreconcile/reinterpret.go` does.

  PATTERN-lym-files decides the worktree marker's file name and its place under `_lym`.
- It mails the prime orch one reconcile notice naming every change it made, and also:
  - every layer that sets `motif.discussion.interactive`, `loom.raddle.auto_approve` or `drift.judge_interactive` to `true`,
    since each now applies at every level;
  - the changes a hub at `halts` gets with no key set, and the arbiter's accept of a deferred round a hub at `full` gets (D2);
  - the hold and the user note on an operator-only step, which both levels get (D3);
  - the widening of `queue-move`, `set-other-key` and `set-capacity` (D1),
    also for a hub whose beam.yaml sets no `beam.autonomy`, where the template default moves from `off` to `halts` and no value is rewritten;
  - under the heading of steps the operator had kept that the orch now takes, each dropped `operator` or `held` cell of a run-stop row,
    such as `accept-held@full: held` or `resume@halts: operator`;
  - each dropped `orch` override on a `halts` cell D4 closes, such as `release-draft@halts: orch`.
- `stopclass.ReadStampedLevel` reads a stored stamp of `off` or `false` as `halts`,
  and the run relay's strip of a line's level stamp still takes `off`.

Rationale: PATTERN-config-layers asks a meaning change to ship a reinterpretation, and `off` is the template default today.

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

None is open.

<!-- lym:carry-over Discussion-Review -->
- Discussion-Review, round 4: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/discussion/round-4-review.md; fixer report: _lym/reviews/discussion/round-4-fixer-report.md.
  - operator-step-classing-reads-error-text (class design, severity BLOCKING, open in rounds 4)
<!-- /lym:carry-over Discussion-Review -->

## Acceptance criteria

- D1, D4: a tier0 test in `internal/stopclass` pins the level set as `halts` and `full`, the verdict set as `operator`, `orch` and `module`,
  that no removed row reads, that an unread level answers the `halts` cell, that no `orch` override is allowed on a `halts` cell of a module row,
  that `feature-note`, `profile-or-project`, `set-autonomy`, `end-review` and `vet-issue` take no override,
  and that `stopclass.Settle` takes no level.
- D1, D10: a broad tier1 `internal/dobbyengine` reinterpretation test takes a beam layer, a profile, a local layer and a task's `run_settings` holding `off`,
  a `task-from-note@full: operator` cell in the hub base file and in a beam worktree's beam.yaml, a cell on a removed row, an `@off` cell,
  a `module` cell set to `orch`, a `release-draft@halts: orch` cell in a local layer,
  `drift.judge_ask_parent: false` in the hub base drift file, a profile block, a layer and `run_settings`,
  and a worktree that is mid-merge at the first walk.
  It checks the rewritten layers and settings, the folded `note-to-task@full: operator` cell in both files,
  that the drift drop runs once behind its marker and keeps a `false` set after it,
  that the mid-merge worktree's `false` is dropped on a later walk,
  and the one notice naming each change and each `true` interactive or auto-approve key.
  A stored `off` stamp reads as `halts`.
- D2, D9: one broad tier1 `internal/dobbyengine` flow test at `halts` takes an idle stall through nudge, piecer and chase,
  checks a knock-off on a gate or dead-driver stall, and checks the piecer's prompt names every verb.
  The idle stall's knock-off is checked once `stall-watch-fixes` has landed.
- D2, D3: the accept and the hand-on are the arbiter agent's verdict, and no Go test drives that verdict, so the criterion pins the two parts Go holds.
  Rows of the `RuleBudget` table test in `internal/arbiterstop/budget_test.go` check, at `halts` and at `full`,
  that a round past its budget whose every open BLOCKING finding the fixer report defers has its accept open,
  that one with an undeferred BLOCKING finding has its continue open until the continue is spent and then neither option,
  that a red-gate round whose open BLOCKING findings are all deferred has its accept closed and its continue open,
  and that a grant at the escalated round, the hard cap's extra round, opens a spent continue.
  `TestPrompt` in `internal/shedarbiter/prompt_test.go` checks that the rendered arbiter prompt states the budget rules in order:
  an unreadable input hands on, then a round whose every open BLOCKING entry is deferred hands on when the accept is closed, and only then the continue;
  so that a red-gate round whose open BLOCKING findings are all deferred goes to the parent at once, by the arbiter's hand-on rule, while RuleBudget leaves its continue open,
  and a held round past the hard cap's extra round goes to the parent.
  On unchanged code the deferred-round row at `full` fails, since RuleBudget closes the accept there.
- D2: a tier0 loom config test checks that `motif.discussion.interactive`, `loom.raddle.auto_approve`, `drift.judge_ask_parent`
  and `drift.judge_interactive` apply at both levels, with the defaults giving today's `halts` behaviour.
- D5: a tier1 run relay flow test at `halts` checks a run's question goes to an answerer,
  a `settle: operator` halt holds the run,
  a stale tick record sends a post straight to the orch,
  and a relay record and an `AUTONOMY` mailbox post left by the old module are taken over,
  with a reply to a taken-over forward that arrives after the first tick answered under `AUTONOMY`.
  The D6, D7, D8 module flow test takes over a draft the old module had already offered, and offers it no second time.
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
- D3: a row of the tier0 `internal/sheddriver` test of `classOf` builds a failed `producer` `Stop` whose `Refusal` field is `shedengine.RefusalOperatorApproval` (new),
  and checks it is classed `operator-step` and handed back; a row with the same error text and an empty `Refusal`, as a socket probe's refusal leaves, is not.
  A row of the `internal/shuttleengine` test that drives `checkStart` checks the approval refusal's error carries the kind and the socket probe's does not.
  One tier1 `internal/dobbyengine` flow test at `full` takes a halt stamped `class: operator-step; settle: operator`, with the run's hold already in place,
  and checks the knock-off post and the `user` note name the commands of the way forward whole,
  the run reads as held with the step as its hold's reason, and no nudge, piecer start or chase fires over it.
  A second relay tick files no second note.
- D6: a tier0 test pins the module package's import set.
- D8: a tier1 `boardcli` test checks `lym board triage start` writes the triage record, refuses while any record stands unconcluded,
  refuses off the owner machine, refuses a run agent's session, refuses where the worktree's own level does not run the module,
  leaves out and names a note whose `note-to-task` cell answers no `module`, and refuses when no note is left;
  a tier1 `dobbyengine` test checks the dobby concludes an agent the verb started, and one an older build left in the state record,
  mails the line of an agent past its deadline once and then removes its record,
  and that the board refuses a write of a strand whose record is marked ended.
- D11: `TestOverviewAutonomyTable_MatchesTheRenderer` and `TestAutonomyLevels_ComparedOnlyInStopclass` pass on the new table and levels.
- Review: D3: `contracts/orchrole/orch-role.md` states the one rule for a run's stops and what the orch reports, and names no removed row.
- Review: D6: `contracts/orchrole/orch-role.md` states that at `full` the orch puts an item to the operator by a user note
  and a keyless knock-off line `[operator] knock-off <item slug>:` posted with `lym creel post` to `<shortname>:SLACK`,
  and that its chat does not count.
- Review: D11: the role files and the board-policy skill name `note-to-task`, the run relay's mail and no removed row, and restate no cell.
- Review: D12: the glossary and core glossary carry the lines D12 gives.
- Review: D1: `pattern/PATTERN-autonomy-table.md` says an unread level answers the `halts` cell.
- Review: D4: the change description shows the table before and after, as `lym beam autonomy` renders each.
- Review: D1, D2, D3, D5: `docs/overview.md`'s autonomy prose names two levels, the run relay and the module's new part,
  and no `held` verdict or level condition on run machinery.
- Review: D2: the comments in the beam, loom, motif and drift templates state no level condition for a key that now applies at every level.
- Review: D3, D5: the stencils under `contracts/stencils/autonomy`, the Bouncer fragments and the arbiter's stencil
  name no `held` verdict, no `accept-held` row and the right sender.
- Review: D5, D6: `pattern/PATTERN-autonomy-module.md`, the new run relay background and `pattern/PATTERN-lym-files.md` name the files of each part.

## PATTERN changes

- `PATTERN-autonomy-table` — changes: Deciding who takes a step at an autonomy level, the operator, the orch or the autonomy module: only `stopclass`'s settlement table and its allowed cell overrides; run machinery has no row; Go asks the resolved cell, the orch reads `lym beam autonomy`. (test)
- `PATTERN-autonomy-module` — changes: Doing full autonomy's board work: only the autonomy module, run by the dobby at `full`, through `lym` verbs as children and its own creel mail to the orch; run machinery and the run relay run at every level, outside it.
- `PATTERN-run-relay` — adds: Bringing a run's post or a dobby line the autonomy module does not take to the orch: only the run relay, at every level, signed `RELAY`; with its tick record stale the item goes straight to the orch; the orch's prompt is the same at every level.

## Notes for the plan writer

- The run relay's code is today's `internal/autonomyengine` minus its release offers.
  The offers' planning moves into the `lym board release-offers` verb, and their mail and cache stay with the module.
- `accept-held` is read today in `internal/arbiterstop`, `internal/loomcli` and `internal/sheddriver`.
- Creel's fallback to the module is wired in `internal/creelcli/daemon.go`.
