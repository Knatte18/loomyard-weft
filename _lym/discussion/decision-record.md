## Goal

Two autonomy levels, the table that says who takes a step, and the carry-over of hubs at off

Takes: run-machinery-core landed: the table holds no run-machinery or run-stop row but the four setting rows, and no held verdict. Code facts: the registry of reinterpretations is internal/configreg/configreg.go, the import allowlist of internal/hubreconcile admits internal/dobbyengine and internal/configreg but not internal/stopclass, internal/driftengine or internal/runprofile, so the cell fold lives in internal/dobbyengine beside autonomycells.go; a new worktree's records are made in internal/fabricengine (weftwiring.go and forkrecords.go), which writes D10's tracked marker.
Delivers: D1 whole. D2's settings bullets: orch-wake, discussion, raddle-proposal and drift-judge go, beam.orch_wake_batched and the four settings decide at every level, and drift.judge_ask_parent defaults to true. D4 whole: the new table with its verdicts operator, orch and module, the note-to-task row in place of the note rows, and the overrides it allows; the code that acted on lym for intake, the triage agent and the tidy removal acts on module from now on, and the orch's role text takes a note step only on a mail. D10 whole, the drift carry with its markers and the one notice included; it lands in the same part as the removal of off, since the config check refuses a layer holding off once the level is gone. D11's renderers, the status bar's and hub view's toggles, the level scan, and the role files' and board-policy skill's use of note-to-task. The glossary lines that name the levels lose off here; D12 as a whole is checked in autonomy-board-module. D11's sentences on the run relay's mail are run-relay-split's, and its Knock-offs rule is autonomy-board-module's.
Exports: stopclass.VerdictModule and the note-to-task action, read in this part by the triage, intake and tidy steps of internal/dobbyengine; the tracked marker's name in internal/fabriclayout, written by internal/fabricengine and read by the carry in this part.

## Scope

The part changes these packages:

- internal/stopclass (about 250 changed lines)
- internal/dobbyengine (about 560 changed lines)
- internal/hubreconcile (about 230 changed lines)
- internal/configreg (about 15 changed lines)
- internal/fabricengine (about 65 changed lines)
- internal/fabriclayout (about 10 changed lines)
- internal/driftengine (about 120 changed lines)
- internal/runprofile (about 40 changed lines)
- internal/loomengine (about 55 changed lines)
- internal/loomcli (about 50 changed lines)
- internal/hubgeom (about 40 changed lines)
- internal/beamsetting (about 15 changed lines)
- internal/beamcli (about 50 changed lines)
- internal/reedengine (about 20 changed lines)
- internal/reedcli (about 10 changed lines)
- internal/sheddriver (about 30 changed lines)
- internal/arbiterstop (about 15 changed lines)
- internal/shedarbiter (about 15 changed lines)
- internal/boardengine (about 30 changed lines)
- internal/viewcli (about 10 changed lines)
- internal/autonomyengine (about 25 changed lines)
- internal/orchroute (about 10 changed lines)
- internal/pawlengine (about 5 changed lines)
- contracts/orchrole (about 30 changed lines)
- contracts/specs (about 20 changed lines)
- internal/heddleengine (about 20 changed lines)
- pattern (about 20 changed lines)
- docs (about 60 changed lines)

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
  - F1 (class decision, severity MEDIUM, open in rounds 2)
  - F3 (class decision, severity LOW, open in rounds 2)
  - d10-per-worktree-drift-carry-not-built (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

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
- D2: a tier0 loom config test checks that `motif.discussion.interactive`, `loom.raddle.auto_approve`, `drift.judge_ask_parent`
  and `drift.judge_interactive` apply at both levels, with the defaults giving today's `halts` behaviour.
- D11: `TestOverviewAutonomyTable_MatchesTheRenderer` and `TestAutonomyLevels_ComparedOnlyInStopclass` pass on the new table and levels.
- Review: D1: `pattern/PATTERN-autonomy-table.md` says an unread level answers the `halts` cell.
- Review: D4: the change description shows the table before and after, as `lym beam autonomy` renders each.
- Review: D2: the comments in the beam, loom, motif and drift templates state no level condition for a key that now applies at every level.

## PATTERN changes

- `PATTERN-autonomy-table` — changes: Deciding who takes a step at an autonomy level, the operator, the orch or the autonomy module: only `stopclass`'s settlement table and its allowed cell overrides; run machinery has no row; Go asks the resolved cell, the orch reads `lym beam autonomy`. (test)

## Rulings

<!-- lym:ruling arbiter-r1-6cca84 -->
- Ruled by arbiter on 2026-12-18, on finding F2, at round 1 at Code-Bouncer of run autonomy-two-levels: Accept the gap. Drift is hub-wide, so no hub worktree has a tracked drift.yaml layer to carry. D10's per-worktree drift bullet, its mid-merge, forked-pair and new-worktree cases, and the fabriclayout marker export reach no file, and the diff stays as it is.
<!-- /lym:ruling arbiter-r1-6cca84 -->

<!-- lym:ruling arbiter-r1-a5f6b1 -->
- Ruled by arbiter on 2026-12-18, on finding F6, at round 1 at Code-Bouncer of run autonomy-two-levels: Accept the gap. This part's reconcile notice names only the hold and the Slack post on an operator-only step, which this build makes. It names no user note, since D3's user note is outside this part's Delivers and no code writes one.
  Follow-up work outside the run, filed as the board note autonomy-two-lev-followup-a5f6b1 (Tell hubs about the operator-step user note when it is built).
<!-- /lym:ruling arbiter-r1-a5f6b1 -->

<!-- lym:ruling arbiter-r2-8e2264 -->
- Ruled by arbiter on 2026-12-18, on finding F1, at round 2 at Code-Bouncer of run autonomy-two-levels: Accept the gap, as ruling arbiter-r1-6cca84 reads. Drift is registered hub-wide, so no hub worktree has a tracked drift.yaml layer to carry. D10's per-worktree drift carry and its fabriclayout marker are not built, and the diff stays as it is.
<!-- /lym:ruling arbiter-r2-8e2264 -->

<!-- lym:ruling arbiter-r2-df78c0 -->
- Ruled by arbiter on 2026-12-18, on finding F3, at round 2 at Code-Bouncer of run autonomy-two-levels: Accept the gap, as ruling arbiter-r1-a5f6b1 reads. The reconcile notice names only the hold and the Slack post that this build makes. D3's user note is outside this part's Delivers, and the follow-up board note autonomy-two-lev-followup-a5f6b1 already carries the later amendment.
<!-- /lym:ruling arbiter-r2-df78c0 -->
