## Goal

A stop that waits for a human is a knock-off, and the orch takes the calls full gives it

Takes: The operator's added entry of 2026-12-05 naming the knock-off: knock-off replaces severe halt at every level in code, stencils, the orch role files, docs and the glossary line in internal/heddleengine/glossary.md; the Slack and relay line opens [operator] knock-off <slug>:, with its producer and every parser (creelengine's slackpost, reportengine's digest) changed together; the closed classes stay as the classes that make a knock-off at full. Persisted names change only with their readers taking the old name too: the dobby's per-run state key severe and the hub event kind and action severe-post. D7 whole: the orch's autonomy text says an orch cell at full, and a board call no row names, is taken and reported afterwards, never proposed, and the profile-or-project row's text in stopclass covers taking an entry out of a project.
Delivers: One name, knock-off, for every stop that waits for the operator, and an orch at full that acts and reports.
Exports: the renamed knock-off identifiers and line prefix in slackengine and dobbyengine

## Scope

The part changes these packages:

- internal/dobbyengine (about 410 changed lines)
- internal/slackengine (about 35 changed lines)
- internal/slackcli (about 5 changed lines)
- internal/creelengine (about 10 changed lines)
- internal/stopclass (about 25 changed lines)
- internal/beamcli (about 10 changed lines)
- internal/reportengine (about 10 changed lines)
- internal/reportcli (about 2 changed lines)
- internal/sheddriver (about 6 changed lines)
- internal/shedadapters (about 2 changed lines)
- internal/hubevents (about 5 changed lines)
- internal/beamsetting (about 2 changed lines)
- internal/orchengine (about 2 changed lines)
- internal/heddleengine (about 2 changed lines)
- internal/retroengine (about 2 changed lines)
- internal/retrocli (about 2 changed lines)
- contracts/orchrole (about 40 changed lines)
- contracts/stencils/retro (about 2 changed lines)
- docs (about 5 changed lines)

## Decisions

### D7 — At `full` the orch takes every call the table gives it and reports afterwards

The orch's autonomy text states that at `full` an `orch` cell, and a board call no row names, is taken without asking the operator,
and reported afterwards, never proposed.
The `profile-or-project` row covers taking an entry out of a project as well as giving it one,
and counts only when the project's chain sets autonomy or a triage key, as today.

Rationale: the operator named the `landlock-trial-binaries` question the weakness of `full`.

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

## Acceptance criteria

- Review: D7: `contracts/orchrole/role-autonomy.md` says an `orch` cell at `full` is taken and reported afterwards, never asked,
  and the `profile-or-project` row's text covers taking an entry out of a project.
