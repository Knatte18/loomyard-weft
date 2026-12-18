## Goal

Run machinery runs at every level, and the orch settles a run's stops as one rule

Takes: The Sketch's decision record, and main with stall-watch-fixes (bb0b3edff) and piecer-hold-own-run (8c88345d9) landed: this part carries both onto D2, so a stall standing after its second chase is posted as a knock-off at every level. Where the code differs from the record's file names: persistFailed is in internal/shedengine/persist.go, knockOffHaltLine in internal/dobbyengine/chaseline.go and runNoticeErrorMax in internal/dobbyengine/runnotice.go. The two Bouncer predicates that read the rows are SpentBudgetEscalates and HardCapOperatorAlone in internal/shedrecipe, wired at internal/loomcli/wiring.go:941. tenting-git-policy-missing adds a refusal of a tented start while the hub's host git policy is not approved; that refusal needs the operator's approval too, so it takes the RefusalOperatorApproval mark as well.
Delivers: D2 but its settings bullets: the rows of the arbiter, landing-rerun, the stall chain, knock-off, the relay's steps (autonomy-route, answerer-start, held-round-hold), beam-drained and file-recurring go, each mechanism runs at every level, and stopclass.Settle takes no level. The rows orch-wake, discussion, raddle-proposal and drift-judge, whose verdict is a setting, stay for autonomy-two-levels. D9 whole. D3's run-stop rows and every accept-held branch go, held leaves the verdict set, and orch-role.md states the one rule. The removed rows join removedAutonomyRows, so a cell a hub still holds on one is skipped and blocks no config write until autonomy-two-levels drops it and names it in its notice. D3's halt classing: RefusalOperatorApproval, its mark in refusedStart, the Refusal field and envelope key, and the operator-step class handed back ahead of the tackler, with the classOf and checkStart test rows; and the knock-off of such a halt carries its way forward whole, with the hold-lift and resume commands. The level off still exists after this part, and today's internal/autonomyengine runs the relay's steps at every level under its present name. The user note, and the command that closes it, are run-relay-split's. The part corrects the docs, stencils and pattern text that name a row it removes.
Exports: shedengine.RefusalOperatorApproval, set by internal/shuttleengine and read by internal/sheddriver in this part; the Stop.Refusal field and the refusal key of the step's error envelope, written by internal/shedverbs and read by internal/sheddriver in this part; stopclass.Settle without a level, called by internal/sheddriver and internal/hubview in this part.

## Scope

The part changes these packages:

- internal/stopclass (about 150 changed lines)
- internal/arbiterstop (about 120 changed lines)
- internal/shedarbiter (about 60 changed lines)
- internal/shedrecipe (about 20 changed lines)
- internal/shedadapters (about 20 changed lines)
- internal/testkit/envkit (about 5 changed lines)
- internal/loomcli (about 110 changed lines)
- internal/sheddriver (about 170 changed lines)
- internal/shedverbs (about 40 changed lines)
- internal/shedengine (about 10 changed lines)
- internal/shuttleengine (about 30 changed lines)
- internal/dobbyengine (about 430 changed lines)
- internal/autonomyengine (about 120 changed lines)
- internal/orchroute (about 15 changed lines)
- internal/hubview (about 10 changed lines)
- internal/beamcli (about 20 changed lines)
- contracts/orchrole (about 45 changed lines)
- contracts/stencils (about 75 changed lines)
- pattern (about 15 changed lines)
- docs (about 35 changed lines)

## Decisions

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

### D9 — The module takes no stall

The stall chain is wholly core (D2), and the module takes no stall.
Rationale: the entry's operator decisions name the piecer as core machinery that runs whatever the level,
which leaves no stall step for the module to decide.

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
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - orch-role-held-line-contradiction (class consistency, severity MEDIUM, open in rounds 1)
  - role-run-calls-drops-tmux-tier-operator-route (class scope, severity MEDIUM, open in rounds 1)
  - summary-merge-danger-understated (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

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
- Review: D3: `contracts/orchrole/orch-role.md` states the one rule for a run's stops and what the orch reports, and names no removed row.
