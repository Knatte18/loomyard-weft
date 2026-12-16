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
Rationale: once run machinery is core and the orch settles a run's stops at every level, `off` and `halts` differ in nothing,
and the operator hardly ever runs at `off`.

### D2 — Run machinery is core

Every mechanism below runs at every level, decided by its own facts and settings, and its table row goes:

- The arbiter: `budget-accept`, `blocking-escalate`, `hard-cap-extend`, `arbiter-ruling` and `tackler-hand-back`.
  Past a spent budget the arbiter accepts a round with a green gate and no open BLOCKING finding,
  and hands a round with an open BLOCKING finding, a red gate or an unreadable input to the run's parent.
  The hard cap grants its one extra round, the arbiter rules decision findings,
  and it takes a tackler's hand-back before the parent, all as at `full` today.
- `landing-rerun`: a landing halted on transient failures only is re-run.
- The stall chain: `chase`, `nudge-await`, `piecer-start` and every piecer verb row (`piecer-resume`, `piecer-respawn`,
  `piecer-nudge`, `piecer-goto`, `piecer-hold`).
  The piecer's prompt names every verb, bound only by the reach `lym tender` gives it.
- `knock-off`: a stall still standing after its chase is posted to Slack wherever the dobby's `SlackReach` check says a post reaches the operator,
  the same check that gates today's post at `full`.
- The run relay's steps (D5): `autonomy-route`, `answerer-start` and `held-round-hold`.
- `beam-drained` and `file-recurring`.
- `orch-wake`: `beam.orch_wake_batched` decides at every level which batchable classes wait for the batched report.
- `discussion`, `raddle-proposal` and `drift-judge`: `motif.discussion.interactive`, `loom.raddle.auto_approve`
  and `drift.judge_ask_parent` decide at every level.
  At `loom.raddle.auto_approve: false` the run's parent approves.
  `drift.judge_ask_parent`'s default becomes `true`; the other two keep theirs (Constraints).

`stopclass.Settle`, the class table that stamps a halt's `settle:` field, drops its level parameter
and answers at every level as it answers at `halts` and `full` today; its own verdicts are no table cells.
Rationale: the operator decided that run machinery is core and stays outside any autonomy module.
The `budget-accept` and `blocking-escalate` rules never overlap, since one takes the clean round and the other the held one,
so core runs both.
The setting keys' defaults are the behaviour `halts` and `full` force today, so a hub that sets none of them sees no change.

### D3 — The orch settles a run's stops as one rule

The rows `resume`, `decision-add`, `design-question`, `accept-clean`, `accept-held`, `scope-note`, `hold` and `promote-sketch`
go from the table, and with `raddle-proposal` (D2) they become one rule of `contracts/orchrole/orch-role.md`.
The rule: the orch settles every stop of a run it parents in the operator's place, at every level.
It reports in its pane each accept over an open BLOCKING finding, a red gate or an unreadable input,
and each hold, with the stop and its reason.
A round still held at the hard cap after its extra round goes to the run's parent, as a held round past its budget does.
A halt stamped `settle: operator` is no stop the orch settles: the run relay holds the run for the operator (D5).
Every `accept-held` branch in Go goes, and `held` leaves the verdict set.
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
The triage agent releases the tasks it makes wherever `release-draft` answers `orch` at the line's level,
so an `operator` cell on `release-draft` keeps every release with the operator.
A row's every cell keeps the enforcement column it has today, the new row's being `code`.
`stopclass.AllowedOverrides` allows `operator` and `orch` on an `operator` or `orch` cell, and `operator` on a `module` cell,
so an override can take a step from the module and give it to the operator, never give the module a step.
Rationale: the five note rows describe one path, and the new row says who carries it end to end.

### D5 — The run relay is core

The run relay is the part of each dobby that takes a run's posts to its parent orch and the dobby's own lines for the orch,
bar the lines the dobby hands the autonomy module (D7).
It runs at every level, in-process in the dobby, and mails the orch signed `<shortname>:RELAY` or `<shortname>:<slug>:RELAY`,
a program `internal/agentname` names.
It is today's `internal/autonomyengine` less the release offers, moved to `internal/relayengine` (new):
forward files, the relay record, the answerer, the hold of a run on a `settle: operator` halt with its `[operator] held` line,
the drop of a stale review escalation or halt line, and the held-turn batching.
`internal/orchroute` and creel's parent resolution route a run's post to the run relay while its tick record is fresh,
and straight to the orch when it is stale; creel's fallback sweep and its tended mark follow the run relay.
At its first tick after the upgrade, the run relay takes over the relay record from the old module directory,
with its forwarded questions, answerers in flight and held halts, and drains the `AUTONOMY` program's mailbox once,
handling each post as its own.
Bound: the run relay acts only on the item kinds it takes today; a stale run relay sends every item to the orch unrelayed.
Rationale: the answerer and the hold are run machinery, so they run at every level,
and the run relay is what lets a question reach the answerer before the orch.

### D6 — The autonomy module

The autonomy module is a plain Go module in `internal/autonomyengine`, rebuilt for the board path alone.
The dobby builds it always and runs it only while `stopclass` says the dobby's worktree's level runs the module, read each tick,
so a level change takes effect at the next tick with no restart.
The module acts only by running `lym` verbs as child processes, through `selfexec.LymBinary` and `internal/runproc`.
It mails the orch through a creel client scoped to its own program, signed `<shortname>:AUTONOMY` or `<shortname>:<slug>:AUTONOMY`,
each mail naming a forward file whose instruction carries the row and its verdict.
It imports no board, dobby, shuttle, creel-engine or tender package; a test pins its import set.
It asks `stopclass.Decide` per item, at the level of the item's entry, and acts by the verdict:

- `module`: it takes the step through its verbs.
- `orch`: on `release-draft` it offers the orch the draft (D8); on any other row it mails the orch the item to take.
- `operator`: it mails the orch the item with the instruction to put it to the operator.

A verb that refuses because the same work already runs, such as a live triage agent, drops the item, since the dobby lines the notes again when due.
Any other failed verb mails the orch the item with the verb's refusal quoted.
Bound: the module writes the board only through the verbs D8 names, each with its `why`,
and a verb's own refusals bind it as they bind an agent.
An entry whose project chain sets `full` under a worktree at `halts` gets no module, and its steps wait for the operator.
Rationale: the operator decided that `full` is one plain Go module that works only through `lym` verbs and mails the orch by creel.

### D7 — How the module learns when to act

The dobby hands the module, in-process, each line it would post the orch for a step a module row covers:
a triage or sweep line, a triage agent's conclusion with its hand-ons, a board-tidy report, and an intake conclusion.
The dobby also calls the module once a probe tick, for its own timers: the intake interval and the release offers.
For the release offers it reads the board through `lym board list` at most once a minute, and only while the module runs.
The dobby's own timed intake step goes; the module's timer replaces it.
The module keeps its state in a never-tracked cache under its directory, as today's module does.
Rationale: the dobby already decides when each line is due, from the triage cadence and its counters,
so the module keeps no second copy of those rules and reads the board only for the one step no line announces.

### D8 — The board path the module carries

- Triage: for a triage or sweep line, the module runs `lym board triage start` (new) with the line's notes.
  The verb starts the triage agent the dobby starts today, its prompt built from the rows at the worktree's level,
  and writes a triage record naming the agent's strand and the line's notes, as `lym board intake start` writes the intake record.
  It refuses while the record names a live strand, and on any machine but the worktree's owner machine.
  The dobby concludes the agent from that record, moves the line's notes into its triage memory and keeps them off later lines while the agent lives,
  and keeps no triage agent entry of its own.
  At `halts` the line goes to the orch, which puts its proposals to the operator.
- Release: the triage agent releases the tasks it makes (D4).
  The module offers the orch every other releasable draft, as today's module does, and the orch releases or leaves it.
- Intake: once each `beam.intake_interval_min`, the prime's module runs `lym board intake start`,
  and mails the orch the intake conclusion's line.
- Tidy: the board-tidy agent stays core and reports at every level.
  Its report carries a removal list, one entry per note with the slug and the landed commit that did its work.
  At `full` the module reads the list, reads each entry again with `lym board get`,
  and removes it with `lym board remove`, its `why` naming the commit,
  only when the entry is a note and no Sketch, unparked, with no outsider text and no `recur`.
  The agent's prompt keeps the rule that a partly done note is not listed.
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
  The hub walk carries the same rename in local layers and in tasks' `run_settings` on every walk,
  as the earlier level renames are carried, so a value an older binary writes later is caught too.
- The reinterpretation folds `beam.autonomy_cells` entries:
  a cell on a row folded into `note-to-task` moves to `note-to-task` at its level, the strictest verdict winning, `operator` over `orch` over `module`;
  a cell whose other row or level no longer exists, or whose verdict D4 no longer allows, goes.
- It drops an explicit `drift.judge_ask_parent: false` from every layer and every task's `run_settings`, since only `off` read it.
- It mails the prime orch one reconcile notice naming every change it made,
  and every layer that sets `motif.discussion.interactive` or `loom.raddle.auto_approve` to `true`, since both now apply at every level.
- `stopclass.ReadStampedLevel` reads a stored stamp of `off` or `false` as `halts`.

Rationale: PATTERN-config-layers asks a meaning change to ship a reinterpretation, and `off` is the template default today.

### D11 — Renderers and scans

`lym beam autonomy`, `AUTONOMY.md` and the overview render the new table from `stopclass`.
The status bar's autonomy button and the hub view toggle between `halts` and `full` only.
`TestAutonomyLevels_ComparedOnlyInStopclass` drops `off` from the levels it matches and keeps every other form.
The orch's role files and the board-policy skill drop every rule that names a removed row, name `note-to-task` where they named the note rows,
and name the run relay's mail beside the module's, in the same change as the sender.
Rationale: PATTERN-autonomy-table has every overview rendered from the resolved table and no prose restating a cell.

### D12 — Glossary lines

`internal/heddleengine/glossary.md` takes these lines, and `internal/heddleengine/glossary-core.md` the matching one-clause lines:

- **autonomy**: how far a worktree's or a task's orch and autonomy module act without the operator, at one of two levels, `halts` and `full`; "auto" is fine. Never: autopilot.
- **halts**: autonomy's default level: the orch settles every stop of the runs it parents, and the board's steps wait for the operator. Never: on, true, off.
- **full autonomy**: autonomy's level `beam.autonomy: full`, which wires the autonomy module into the dobby; "full auto" and "auto full" are fine. Never: unattended mode, overnight mode, autopilot.
- **autonomy module**: the Go module the dobby runs at `full`, which carries the board path from note to released task, intake and board tidying through `lym` verbs and mails the orch, signed `<shortname>:AUTONOMY`. Never: autopilot, autonomy agent.
- **run relay**: the core part of each dobby that takes a run's posts and the dobby's lines for the orch, starts an answerer for a question, holds a run on a `settle: operator` halt and mails the orch, signed `<shortname>:RELAY`. Never: relay alone, which is the Slack relay; router; autonomy module.
- **settlement table**: the one table in lym that decides, per step and autonomy level, whether the operator, the orch or the autonomy module takes it. Never: rule book, policy.
- **answerer**: the cold agent the run relay starts for a run agent's question, which answers within the run's records or hands the question on. Never: question agent.

The triage agent's and the intake agent's lines name the autonomy module as their starter under full autonomy.
Rationale: the change gives `autonomy module` a new meaning and adds the run relay, which the glossary must carry.

## Constraints

- Settings defaults, read in the templates at this worktree's base:
  `motif.discussion.interactive` is `false` in `internal/loomengine/motif.yaml`;
  `loom.raddle.auto_approve` is `false` in `internal/loomengine/template.yaml`, whose comment says `halts` and `full` hand the approval to the parent;
  `drift.judge_ask_parent` is `false` in `internal/driftengine/template.yaml`, and the `drift-judge` row forces it on at `halts` and `full`.
- `stopclass.Settle` in `internal/stopclass/stopclass.go` answers `halts` and `full` alike; its `off` case only skips the operator verdict.
- `lym creel post` signs a post with the caller's pane identity and has no flag to sign as a program (`lym creel post --help` at this base),
  so the module's mail goes through an in-process creel client scoped to its program, not through a verb.
- `lym board intake start` exists, takes no payload, writes the intake record the dobby concludes from,
  and refuses on any machine but the prime's owner (`lym board intake start --help`).
  No `lym board triage` verb exists (`lym board --help`).
- `stall-watch-fixes` reads the `knock-off` row for its second-chase post, and `piecer-hold-own-run` names the `piecer-hold` row.
  Whichever of this run and those tasks lands second carries the other's change onto its own.
  With both landed, a hub at `halts` posts a stall standing after its second chase as a knock-off wherever `SlackReach` holds,
  idle and row-overrun stalls included.
- Every PATTERN entry's rule text stays within 280 characters, the cap `MaxEntryTextChars` sets in `internal/pattern/check.go`.
- `PATTERN-autonomy-table`: no production Go file outside `internal/stopclass` compares a level, the module's wiring check included.
- `PATTERN-config-layers`: the meaning change ships as a reinterpretation run by `hubreconcile`, never a hand edit of a hub's files.
- `PATTERN-child-processes`: the module's `lym` children are logged, waited on and named through `selfexec.LymBinary`.
- `PATTERN-agent-addressing`: the run relay's and the module's senders are lym programs, named through `internal/agentname`.

## Auto-mode assumptions

- D1: `off` goes as a level.
- D2: the arbiter accepts a clean round past its budget at every level; `drift.judge_ask_parent` defaults to `true`.
- D5, D6: the run relay is a new core package and sender; the autonomy module keeps its name and package.
- D7: the module takes its input in-process from the dobby.
- D8: the board-tidy agent stays core, and the module acts only on its removal list.
- D9: the stall chain is wholly core.

## Open risks

- The entry's Idea gives the module "what follows a stall that stands: a piecer, or a creel post to the orch",
  while its operator decisions make the piecer core at every level.
  D9 follows the operator decisions; the parent may say the module should still choose between piecer and orch at `full`.
- The entry names promote and release among the module's verbs; D8 leaves both with the triage agent the module starts,
  and the release of every other draft with the orch.
  The parent may say the module should release drafts that pass a mechanical test itself.

## Acceptance criteria

- D1, D4: a tier0 test in `internal/stopclass` pins the level set as `halts` and `full`, the verdict set as `operator`, `orch` and `module`,
  that no removed row reads, that an unread level answers the `halts` cell, and that `stopclass.Settle` takes no level.
- D1, D10: a broad `internal/dobbyengine` reinterpretation test takes a beam layer, a profile, a local layer and a task's `run_settings` holding `off`,
  a `task-from-note@full: operator` cell, a cell on a removed row, an `@off` cell, a `module` cell set to `orch`,
  and `drift.judge_ask_parent: false` in a layer and in `run_settings`.
  It checks the rewritten layers and settings, the folded `note-to-task@full: operator` cell,
  and the one notice naming each change and each `true` interactive or auto-approve key.
  A stored `off` stamp reads as `halts`.
- D2, D9: one broad `internal/dobbyengine` flow test at `halts` takes an idle stall through nudge, piecer, chase and knock-off,
  and checks the piecer's prompt names every verb.
- D2, D3: one broad arbiter test at `halts` and at `full` checks a clean round past its budget is accepted,
  a held round past its budget goes to the parent, and the hard cap grants its extra round and then hands a held round to the parent.
- D2: a loom config test checks that `motif.discussion.interactive`, `loom.raddle.auto_approve` and `drift.judge_ask_parent` apply at both levels,
  with the defaults giving today's `halts` behaviour.
- D5: a run relay flow test at `halts` checks a run's question goes to an answerer,
  a `settle: operator` halt holds the run and sends the `[operator] held` line,
  a stale tick record sends a post straight to the orch,
  and a relay record and an `AUTONOMY` mailbox post left by the old module are taken over.
- D6, D7, D8: one module flow test at `full` hands a triage line, an intake tick, a tidy report with a removal list and a releasable draft.
  It checks that the module ran `lym board triage start`, `lym board intake start` and `lym board remove` as children,
  skipped a listed Sketch and a parked note, offered the draft to the orch, and mailed the hand-ons signed as the module.
  A second triage line while the agent lives is dropped.
  With `note-to-task@full: operator` the line reaches the orch with the operator instruction.
  At `halts` the same lines reach the orch and no child runs.
- D6: a test pins the module package's import set.
- D8: a `boardcli` test checks `lym board triage start` writes the triage record, refuses while it names a live strand and refuses off the owner machine,
  and a `dobbyengine` test checks the dobby concludes an agent the verb started.
- D11: `TestOverviewAutonomyTable_MatchesTheRenderer` and `TestAutonomyLevels_ComparedOnlyInStopclass` pass on the new table and levels.
- Review: D3: `contracts/orchrole/orch-role.md` states the one rule for a run's stops and what the orch reports, and names no removed row.
- Review: D11: the role files and the board-policy skill name `note-to-task`, the run relay's mail and no removed row, and restate no cell.
- Review: D12: the glossary and core glossary carry the lines D12 gives.
- Review: D1: `pattern/PATTERN-autonomy-table.md` says an unread level answers the `halts` cell.
- Review: D4: the change description shows the table before and after, as `lym beam autonomy` renders each.

## PATTERN changes

- `PATTERN-autonomy-table` — changes: Deciding who takes a step at an autonomy level, the operator, the orch or the autonomy module: only `stopclass`'s settlement table and its allowed cell overrides; run machinery has no row; Go asks the resolved cell, the orch reads `lym beam autonomy`. (test)
- `PATTERN-autonomy-module` — changes: Doing full autonomy's board work: only the autonomy module, run by the dobby at `full`, through `lym` verbs as children and its own creel mail to the orch; run machinery and the run relay run at every level, outside it.
- `PATTERN-run-relay` — adds: Bringing a run's post or a dobby line the autonomy module does not take to the orch: only the run relay, at every level, signed `RELAY`; with its tick record stale the item goes straight to the orch; the orch's prompt is the same at every level.

## Notes for the plan writer

- The run relay's code is today's `internal/autonomyengine` minus its release offers, which stay with the module.
- `accept-held` is read today in `internal/arbiterstop`, `internal/loomcli` and `internal/sheddriver`.
- Creel's fallback to the module is wired in `internal/creelcli/daemon.go`.
