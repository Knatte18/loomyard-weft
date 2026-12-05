## Goal

At full the arbiter rules closed-scope decision findings and grants one extra round at the hard cap

Takes: D3 whole: the arbiter's ruling, its Decision for note naming the arbiter as the one who ruled, accept or continue --in-scope below the hard cap and accept at it, its hand-on cases. D4 as the added entry of 2026-12-05 on the arbiter's extra-round judgement replaces it: at the hard cap with an open BLOCKING finding the arbiter judges whether one extra round is worth it; yes records the grant once per review segment per run, read by every cap reader D4 names, and the arbiter runs continue below the raised cap; no goes to the orch, whose no makes the stop a knock-off (the term of the added entry, written here as the code's current severe halt until full-knock-off renames it). Every call the arbiter takes records a hub event with actor arbiter and class lym-settle, in loomcli's and battencli's settle wiring, per the added entry on naming the actor. The D4 and D5 criterion's raised-cap stop is the orch's knock-off, and its grant follows the arbiter's yes; full-landing-rerun carries that criterion.
Delivers: At full the arbiter closes a review segment with its ruling, and a capped segment with an open BLOCKING finding gets one judged extra round before the orch sees it.
Exports: the per-segment grant record in shedadapters and its reader, which every cap reader and the arbiter's eligibility use

## Scope

The part changes these packages:

- internal/shedadapters (about 480 changed lines)
- internal/loomcli (about 300 changed lines)
- internal/arbiterstop (about 180 changed lines)
- internal/shedarbiter (about 370 changed lines)
- internal/sheddriver (about 250 changed lines)
- internal/battencli (about 20 changed lines)
- contracts/stencils/loom (about 70 changed lines)

## Decisions

### D3 — At `full` the arbiter rules a closed-scope decision finding and closes the segment

When the `arbiter-ruling` row answers `lym`, the arbiter at a cause-`decision` escalation rules every decision finding
the board entry and the record do not settle, instead of handing it on, when its ruling keeps the task within the entry's goal:
keep or revert a change in the diff, accept a gap, or read how far a record decision reaches.
For each ruling it files a board note titled `Decision for <slug>: <call>` through `lym board upsert`, kind note, with no record file.
The note's slug is made from the run's slug, the perch, the round and the finding's id,
so a relaunched arbiter rewrites the same note and a later round's finding gets its own.
A ruling whose correctness rests on an action no run agent can take,
such as a measurement from the prime or a hub-wide key the change needs to be right, hands on as today.
An outside action that is a follow-up independent of the ruling is named in the same note,
and the segment still closes: the run waits on no such action.

It then closes the segment with the ruling in the verb's why:

- below the hard cap, a ruling that leaves the fixer work closes with `lym loom circling continue --in-scope <id>`;
- below the hard cap, a ruling that leaves no fixer work closes with `lym loom circling accept`
  when the round has no open BLOCKING finding and a green gate, the `accept-clean` case of the three archived hand-ons;
  a continue would re-run the round, whose reviewer reads no `Decision for` note and raises the same finding again;
- at the hard cap, `lym loom circling accept`, and a ruling that leaves fixer work names that work in its note as a follow-up.

It writes `verdict: resume`, and the settle is a `lym-settle` event.

It still hands on when:

- the closing verb's row answers `held` or `operator`, as `accept-held` does at `full`;
- a ruling leaves no fixer work over an open BLOCKING finding or a red gate, since its accept is `accept-held`;
- a verb refuses or an input is unreadable;
- the ruling would add work outside the entry's goal, a scope change;
- the ruling's correctness rests on an action no run agent can take.

Rationale: in all three archived hand-ons the arbiter's question already carried the ruling the orch then took,
and the stencil gave it no channel but hand-on.
Bound: the ruling closes one segment of one run; it changes no record decision and no board entry but its own notes,
and the orch reads each ruling in its report and can act on its note.
At `off` and `halts` the arbiter hands on as today.

### D4 — At `full` the hard cap with an open BLOCKING finding grants one extra round, then a severe halt

When a review segment reaches its hard cap with an open BLOCKING finding and the `hard-cap-extend` row answers `lym`,
the driver records a grant in the run's records that raises that segment's effective hard cap by one,
then sends the stop to the arbiter instead of relaying it to the operator.
The Bouncer escalates such a round with cause `budget`, not `hard-cap`:
its soft-cap window counts the hard cap as open, and an open BLOCKING finding there escalates with cause `budget`
(`settleUndecided` in `internal/shedadapters/bouncer.go`).
So the grant and the arbiter's rule key on the round being at its hard cap with a grant, whatever the escalation's cause.
At an escalation at the hard cap whose segment holds a grant, of any cause,
the arbiter runs `lym loom circling continue` below the raised cap,
and rules each open decision-class finding as D3 does, with `--in-scope <id>` when the ruling leaves the fixer work.
The circling verb's in-scope check admits an escalation whose segment holds a grant, of any cause,
as it admits a `decision` one.
A grant opens that continue whatever the arbiter's budget ruling (`internal/arbiterstop/budget.go`) says
of the segment's one continue past a spent budget, so an earlier budget continue in the segment does not close it.
The grant covers every review segment, Harden-Bouncer's included.
Every reader of the cap reads the grant: the circling verb's cap check,
the loom review loop's cap, which is the Bouncer's `atHardCap`, read by its soft-cap window and its later rounds,
Harden-Bouncer's cap reader, which reads `hardener.hard_max_bounces` on its own path,
the arbiter's budget ruling, the driver's awaits-operator fact and the arbiter's eligibility.
The Bouncer writes the escalation's awaits-operator mark and way-forward text at the old cap, before the grant exists,
so the driver's fact and the arbiter's eligibility read the grant over that recorded mark.
The grant is once per review segment per run, so a restarted or handed-over driver reads it and never grants a second.
At the raised cap, the stop is the `operator-step` severe halt it is today.
The grant is a `lym-settle` event.

Rationale: an open BLOCKING finding at the cap is often one fixer round short, and the round costs less than an operator wait.
Bound: one round per segment per run; `accept-held` stays `held` at `full`, so no accept passes over the BLOCKING finding.

### Added after Discussion (arbiter, 2026-12-05): The parent's directions frame the design

Decision: The Goal's frame rests on two directions from the run's parent, ly:orch, on 2026-12-05, recorded in the support log's Interview. Creel #5823 (Turn 1): a watcher inside lym settles or batches small events and mails the orch only for an event that needs judgement; the entry's six rules are inputs, not the design. Creel #5825 (Turn 3): which event classes wake the orch, which are batched, and the interval are config, not code; weigh which calls go to cold one-shot agents with a fitted model, such as Sonnet triaging bug notes into tasks, and which need the orch's context. Later rows read the frame from this entry and the support log.

Rationale: Review finding F10 of Discussion round 1 found the frame recorded only in creel mail; the support log's Turns 1 and 3 already hold both mails, so this entry records them in the decision record.

### Added after Discussion (arbiter, 2026-12-05): D5 and D6 stand in place of entry rules 3 and 4

Decision: D6 stands: no fresh-agent retry is added for a writer row blocked with class unnamed (entry rule 3), and the tackler's hand-back names a recommended option first. D5 stands: at full, lym re-runs once a landing halted on a transient kind, in place of entry rule 4's retry when the parent lock frees. The writer drops the Open risks bullet that asks the run's parent about rules 3 and 4.

Rationale: Creel #5823 makes the entry's rules inputs, not the design. Rule 4's trigger never fires: a busy parent lock is no halt, since internal/parentlock waits for the lock; the archived landing halt (landing-lock-rerun-waste) was a budget-only failure, which D5's re-run covers, so D5 keeps rule 4's aim of a retry before the stop reaches the orch and changes only its trigger. Rule 3's one archived case (farm-dotnet-warm-tree) was a scope choice a fresh writer would ask again, and the driver already sends a blocked writer row to the tackler. Neither ruling widens the task's scope: D6 builds less than rule 3, and D5 builds what rule 4 asks with a trigger that fires.

### Added after Discussion (parent, 2026-12-05): F10 (1): D9's triage agent is out of scope

Decision: This task does not build D9's cold triage agent, its board guard, the triage-agent row or its glossary lines. D9 keeps only its seating table; the triage agent is filed as a board note for a new task. The writer drops the triage Open risks bullet.

Rationale: Full autonomy, narrower reading: the board entry is about stops at full and never names note triage; the operator's creel #5825 asked only to weigh cold agents, not to build one here.

### Added after Discussion (operator, 2026-12-05): Notes full autonomy skips, and who keeps the overview

Decision: The board gets a flag on a note that full autonomy skips, so one-shot agents do not assess the same note again and again. An agent that assesses a note may set the flag with its reason, such as needing much manual input from the operator. Triage at full covers enhancement and feature notes as well as bugs. One-shot agents act within their settlement-table row and write their why to the event record; the orch keeps the overview across runs (overlap, depends_on, account pacing, scope) and reads a digest it may override. Building the triage agent itself stays in full-triage-agent.

Rationale: Operator in chat, 2026-12-05: many E and F notes end as not now, and repeated assessment by one-shot agents is waste.

### Added after Discussion (operator, 2026-12-05): D1: run notices and chases go to a cold piecer agent, one per stop, before the orch

Decision: A new cold one-shot role, the piecer, takes the run-notice class (dead driver, usage limit, API-error stall, quiet child) and the chase class at full, instead of waking the orch. Each stop gets its own piecer, so stops settle in parallel and none waits on a shared agent. Its model is a config key, default Haiku 5.5 kept under 100k context. Its verbs are bounded: resume, respawn, nudge an agent by creel, goto and hold, each asking its settlement-table row and writing its why to the event record. Like the tackler it escalates to the orch quickly: on any doubt, and for every stop that needs the view across runs (overlap, accounts, scope). A stop the arbiter could not settle still goes to the orch, never to the piecer. What a piecer settles is a lym-settle event in the batched report, which the orch reads and may override. Before any piecer starts, lym drops a stale stop whose run has already moved on. 'landing' in D1's table means a run that landed; a halted landing is a hand-back. The rest of D1 stands: landing and lym-settle batched by default, beam.report_batch_min default 60.

Rationale: Operator in chat, 2026-12-05: most of these stops are quick fixes for a cold agent and need not disturb the orch; a cheap model per stop costs less than an orch wake. The name piecer: in spinning mills, piecers walked the machines joining broken threads while they ran; tackler belongs to shed.

### Added after Discussion (operator, 2026-12-05): D3 stands; every call a cold agent takes names that agent in the event record

Decision: D3 stands as written. Every call the arbiter, the tackler or the piecer takes on its own, under D3, D4, D5, D6 or D1's piecer, records a hub event in the event record that names the agent as the actor (arbiter, tackler or piecer), the run, the stop, the call and its why. D3's Decision-for board note also names the arbiter as the one who ruled. The batched report and lym report digest show the actor of each lym-settle event.

Rationale: Operator in chat, 2026-12-05: every such call must be recorded, showing that the arbiter took it, so the operator can see who decided what.

### Added after Discussion (operator, 2026-12-05): D4: a piecer judges the extra round at the hard cap; the orch decides when it says no

Decision: At full, when a review segment reaches its hard cap with an open BLOCKING finding, a piecer judges whether one extra round is worth it. If it judges yes, the grant and the arbiter-run round follow as D4 says, once per review segment per run. If it judges no, it escalates to the orch. If the orch also judges the run should not go on, the stop is a severe halt that waits for the operator and is posted to Slack when the slack button is on. No accept ever passes over an open BLOCKING finding. The piecer's and the orch's call each record a hub event naming the actor, as the D3 addition says.

Rationale: Operator in chat, 2026-12-05: a cold piecer decides whether the extra round is fine; only when it is not does the orch look, and only the orch's no makes it a stop for a human.

### Added after Discussion (operator, 2026-12-05): A stop that waits for a human is a knock-off, replacing severe halt

Decision: The term for a stop that waits for a human is knock-off, at every autonomy level. It replaces severe halt in code, stencils, the orch role files, docs and the glossary (internal/heddleengine/glossary.md), whose knock-off line says: a stop that waits for the operator, posted to Slack when the slack button is on; never: severe halt, critical halt, blocker. The Slack and relay line opens [operator] knock-off <slug>: in place of [operator] severe halt. Every place D4 and the other decisions say severe halt reads knock-off. The closed classes autonomy names stay as they are, now as the classes that make a knock-off at full.

Rationale: Operator in chat, 2026-12-05: a stop needing a human needs its own weaving name; knock-off is the loom motion that stops the loom on its own until the weaver comes.

### Added after Discussion (operator, 2026-12-05): D5 stands as written

Decision: The operator approved D5 as written: at full lym re-runs once a landing halted on a transient kind, and a second transient halt in the same Finalize visit goes to the orch.

Rationale: Operator in chat, 2026-12-05, going through D1-D10.

### Added after Discussion (operator, 2026-12-05): D6: an unnamed writer block goes tackler, then arbiter, then orch

Decision: At full, a writer row blocked with class unnamed goes first to the tackler, as today. A tackler hand-back goes to the arbiter before the orch. The arbiter takes the tackler's recommended option, or its own, when the call keeps the task within its board entry's goal and its decision record: it records the call with lym loom decision add --by arbiter (such as a bug entry's No bug fixed) and resumes the run. It hands on to the orch, as D3's hand-on cases say, for a scope change, a call that needs an action no run agent can take, or a call that needs the view across runs. Every call names its actor in the event record, as the D3 addition says. No fresh writer retry is added. The tackler's hand-back still names one recommended option first.

Rationale: Operator in chat, 2026-12-05: the arbiter belongs between the tackler and the orch here; the parent-lock-grant-order stop that reached the orch today was a call within the entry the arbiter could have taken.

### Added after Discussion (operator, 2026-12-05): D7 stands as written

Decision: The operator approved D7 as written.

Rationale: Operator in chat, 2026-12-05, going through D1-D10.

### Added after Discussion (operator, 2026-12-05): D8: a rendered digest file in the Bolt root, important events only, last 24 hours

Decision: The dobby renders digest.md in the Bolt checkout's root, beside README.md and board.html, at every report flush and at least once per beam.report_batch_min. It holds the last 24 hours, rolling, newest first, grouped by entry, and only important events: knock-offs, every call the arbiter, tackler, piecer or orch took with its actor and why, landings, releases, holds, and the operator's decisions. Chases, progress lines, routine replies and config noise are left out. Each hub event gains an importance mark that decides this; lym report digest keeps showing every event, and gains a flag that shows the important ones alone. The rest of D8 stands.

Rationale: Operator in chat, 2026-12-05: the event record is JSON lines the operator never sees, and lym report digest prints too much; coming back after a night, the operator wants one short readable list of what happened and who decided what.

### Added after Discussion (operator, 2026-12-05): D8: digest.md is rendered mechanically from the event record, as README.md is from board.json

Decision: digest.md in the Bolt root is rendered mechanically from hub-events.jsonl the way README.md is rendered from board.json: by the same render path, on every append to the event record and on replay of another machine's lines, committed with the record. No agent writes it, and the dobby's flush does not render it. Its content stays as recorded: the last 24 hours rolling, newest first, grouped by entry, important events only, each with its actor and why. This replaces the earlier entry's line that the dobby renders it at each flush.

Rationale: Operator in chat, 2026-12-05: README.md rendered mechanically from board.json works very well; the digest is to work the same way.

### Added after Discussion (operator, 2026-12-05): D4's extra-round judgement is the arbiter's; D9 seats the calls by role

Decision: This replaces the piecer in the earlier D4 entry: at full, at the hard cap with an open BLOCKING finding, the arbiter judges whether one extra round is worth it. Yes grants the round once per review segment per run; no goes to the orch; the orch's no makes the stop a knock-off. D9's seating stands with these roles: the tackler repairs a stopped step inside the drive and hands back with a recommended option; the arbiter (Opus) takes calls on the run's content and scope within its entry: decision findings (D3), the D4 extra round, and tackler hand-backs (D6); the piecer (cold, started by the dobby, model a config key defaulting to Haiku 5.5 and upgradable to Sonnet by config alone) takes operational stops from outside the drive: run notices and chases (D1), with verbs resume, respawn, creel nudge, goto and hold, and never a content or design call; the orch keeps what the arbiter could not settle, release order, queue, cross-run conflicts, accounts, knock-off classification, and note triage until full-triage-agent seats it. D10 stands as written.

Rationale: Operator in chat, 2026-12-05: the D4 judgement weighs review findings, which is the arbiter's field; the piecer keeps the machinery running and may be upgraded by config when needed.

## Constraints

- PATTERN-autonomy-table: every new lym action asks `stopclass.Decide` on its D2 row; no Go outside `internal/stopclass` compares a level.
  `beam.orch_wake_batched` is the `setting` cell's named key, as `stopclass`'s other setting keys are.
- PATTERN-hub-events: the flush's event and the new run-notice events are recorded through `internal/hubevents`,
  and a failed write never fails its caller.
- PATTERN-tolerant-records: the new `class`, `beam` and `delivery` fields on hub events are optional;
  an older line without them is read as before.
- PATTERN-config-key-names and PATTERN-config-layers: the new `beam` keys are named through `configengine`'s key-name helper.
- PATTERN-daemon-wakeups: the flush runs on the dobby's tick and adds no wait of its own.
- PATTERN-sole-parsers: D5's driver reads the typed landing-halt kind, never the halt's reason text.
- PATTERN-stencil-ownership: the arbiter, tackler and orch-role wording lives in their stencils.
- The arbiter's `verdict: resume` at a review escalation needs a circling decision recorded first (`internal/shedarbiter/call.go`);
  D3 keeps that order.
- `--in-scope` is checked in code only for cause `decision` and a decision-class finding (`internal/shedadapters/circling.go`);
  D4 widens the cause check to an escalation of any cause whose segment holds a grant.
  D3's entry-goal bound is held by the stencil and the review.

## Auto-mode assumptions

- D1: the dobby hosts the parent's watcher, and the batchable classes and both keys' defaults are the writer's picks.
- D1: the new keys sit under the `set-triage-keys` row, as siblings of the triage keys.
- D5: the transient set is the writer's pick from the halt kinds D5 introduces.

## Open risks

- D3 lets the arbiter close a segment on its own reading of a decision finding; a wrong reading lands before the orch reads the report.
  The orch can still act on the ruling's note.
- D4's extra round costs one fixer and one review round per capped segment at `full`.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - extra-round-grant-before-continue-checks (class design, severity MEDIUM, open in rounds 1)
  - operator-decide-step-contradicts-arbiter-stencil (class consistency, severity MEDIUM, open in rounds 1)
  - ruling-note-slugs-untested (class design, severity MEDIUM, open in rounds 1)
  - ruling-notes-share-parent-decision-title (class consistency, severity MEDIUM, open in rounds 1)
  - rulings-not-limited-to-closed-scope (class scope, severity MEDIUM, open in rounds 1)
  - settle-event-draft-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D3: a broad arbiter test at `full` on a cause-`decision` escalation
  whose finding the record does not settle files the decision note.
  With no fixer work, no open BLOCKING finding and a green gate,
  it records `accept`, consumes `verdict: resume` and resumes the run;
  with fixer work, it records `continue --in-scope`; at `halts` the same stop hands on.
  On a cause-`budget` escalation at the hard cap whose segment holds a grant,
  the arbiter records `continue` below the raised cap, with `--in-scope` for its decision-class finding. Tier 0.
- D4: a circling verb test admits `--in-scope` on a cause-`budget` escalation at the hard cap whose segment holds a grant,
  and refuses it on one without a grant. Tier 0.
- Review: D3: `contracts/stencils/loom/loom-template-arbiter.md` gives the arbiter at `full` the ruling and the note,
  both closing verbs below the hard cap, `continue --in-scope` for fixer work and `accept` for none,
  and `accept` at the hard cap;
  it lists D3's hand-on cases,
  and gives it D4's ruling at an escalation at the hard cap whose segment holds a grant, of any cause.
