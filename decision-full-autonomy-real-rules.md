# Decision record — full-autonomy-real-rules

## Goal

At `beam.autonomy: full`, lym watches the runs itself and wakes the orch only for a judgement call that needs the orch.
The parent's frame (creel #5823 and #5825, 2026-12-05) governs:

- a watcher inside lym settles or batches small events, and sends one creel mail to the orch only for an event that needs judgement;
- which event classes wake the orch, which are batched, and the batch interval are config, not code;
- a cold one-shot agent, its model fitted to the job, takes a call that needs no orch context, since a wake of the long-lived orch costs more.

The entry's six numbered rules are inputs to that design;
the support log's Turn 2 holds the archived records each rule was checked against.

## Scope

In: the decisions below, D1 to D10, each at `full` only unless it says otherwise.

Out:

- Every `operator` and `held` cell at `full` stays as it is: an accept over an open BLOCKING finding or a red gate,
  cancel, `project-or-wide`, a queue move, a hub-wide config key, and a run whose entry landed work has overtaken.
- A fresh-agent retry of a writer row blocked with class unnamed (entry rule 3); see D6.
- Retrying a landing halt when the parent lock frees (entry rule 4 as worded); see D5.
- The farm-lease cause of a budget finding, which note `budget-finding-farm-draining` owns.
- `orchengine.Watcher`, which watches the orch session's own context and stays as it is.
- Severe posts and the triage line: they keep their own paths and are no D1 class.
- D9's cold triage agent, its board guard, `triage-agent` row and glossary lines (parent's added entry);
  task `full-triage-agent` builds them.

## Decisions

### D1 — The dobby is lym's watcher; config names which event classes are batched

Every run event the dobby or the driver sends the orch belongs to one event class:

| Class | Events | Batchable |
|---|---|---|
| `hand-back` | a driver hand-back to the run's parent | no |
| `chase` | a `[dobby chase]` line | no |
| `run-notice` | a `[dobby notice]` line: dead driver, usage limit, API-error stall, quiet child | yes |
| `landing` | the landing notice of a run that landed, bar a motif run's Sketch line | yes |
| `lym-settle` | a stop or action lym or one of its cold agents settled alone (D3, D4, D5) | yes |

`hand-back` and `chase` always wake the orch at once: the dobby's chase posts a standing stall as severe
one `beam.halt_chase_min` after its chase, so a batched one would reach the operator before the orch.
A motif run's Sketch line always wakes, since nothing else follows it up.

How a class reaches the orch is the settlement row `orch-wake` (D2), asked at the run's level:
at `off` and `halts` its verdict is `orch`, and every event mails the orch at once, as today;
at `full` it is `setting`: the site, holding that verdict, reads `beam.orch_wake_batched` and batches its class if listed.
The site reads the key from the `beam.yaml` of the run's parent beam worktree, the worktree whose dobby flushes the event,
never from the task worktree's own files.
The key lists batchable classes only; `configengine`'s check refuses any other.
Its default is `landing` and `lym-settle`.
`beam.report_batch_min` is the batch interval, default 60, at least 1.
Both are per-worktree `beam` keys, set in the worktree's `beam.yaml` under the `set-triage-keys` row,
which the row's text extends to cover them; no run's `run_settings` sets them.
`beam.land_notice` still decides whether a landing is owed a notice at all; `beam.orch_wake_batched` decides only how an owed one goes.
A batched landing records its `landing`-class hub event first,
and clears `landnotice`'s owed line only once that append succeeded;
a failed append leaves the notice owed, and it posts at once, as at `halts`.
The dobby's event seam returns the append's error for this, and the dobby acts on it without failing.

Every dobby holds a report flush, whatever its own level;
it sends nothing while no `batched` event of its scope is unreported.
So an event batched by a run at `full` under a beam at another level is still reported,
and so is one batched before the beam's level changed.
Once per `beam.report_batch_min`, it reads the event record and sends the orch one creel mail
listing every batched event not yet reported, one line each with its run, class and why; when it has none, it sends nothing.
The flush takes the events of runs whose parent beam is the dobby's worktree's beam, looked up on the board by the event's slug.
Every event of the five classes records a hub event carrying a new `class` field, a run notice included, which records none today.
Each such event also records two new fields:
`beam`, the worktree of the beam its run or agent serves, and `delivery`, `batched` or `wake`, how it reached the orch.
An event with no slug, or whose slug the board no longer holds, is scoped by its `beam` field.
The flush's mark holds every event id it reported within `report.event_retention_days`.
Each flush lists every `batched` event of its scope since the retention bound whose id the mark does not hold.
So an event another machine stamped earlier is reported once,
though it reaches this record only by that machine's push and replay.
The mark advances, and its ids count as reported, only after the flush's creel post went out;
a failed post is retried on the next tick.
The mark is a never-tracked cache under `.lym`, named by `lymdirs`; a fresh machine without it starts from the dobby's start time.

Rationale: the event record already holds every event with its why, so the flush needs no store of its own,
and a wake costs the orch a turn that a batched line does not.
`internal/hubevents/doc.go` sets the mark's rule:
an append stamps its line under the board lock and commits it at once, and a failed commit is left to the pusher;
replay merges another machine's lines by id, so no interval bounds how late a line arrives.
Bound: the flush only delivers; it settles nothing and holds nothing back from the event record.
A batched class delays the orch's sight of an event by at most one interval after it reaches this machine's record;
no batchable class holds a run waiting on the orch.

### D2 — Settlement-table rows for the new actions and for delivery

`internal/stopclass/actions.go` gains these rows; each site asks `stopclass.Decide` and compares no level:

| Row | Action | off | halts | full |
|---|---|---|---|---|
| `orch-wake` | how a run event of a batchable class reaches the orch | orch | orch | setting: `beam.orch_wake_batched` |
| `arbiter-ruling` | the arbiter ruling a decision finding the record does not settle, after the scope closed | none | none | lym |
| `hard-cap-extend` | one extra review round at the hard cap with an open BLOCKING finding | none | none | lym |
| `landing-rerun` | lym re-running a landing halted on transient failures only | none | none | lym |

`none` keeps today's path for its row.
The orch's autonomy text and the overview's autonomy block render the rows from the table.

Rationale: PATTERN-autonomy-table puts every level answer in one table, and a `setting` cell hands a level's answer to config.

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

### D5 — At `full` lym re-runs a landing halted on transient failures once

`landingshed` gains a typed landing-halt kind.
It sets one at every halt `landingshed.HandsBack` admits today, one kind per cause:
a gate runner crash, a memory-pressure stop, a gate config refusal, budget-only failures, a spent fixer,
a fix review out of rounds, a turn without a usable result, a tree left dirty, a moved remote ref,
a lock record that does not name the run, and a pawl run's escalate halt.
An owner halt is no landing halt and stays as it is.
Today a landing halt is a reason string that `landingshed.HandsBack` sorts by prefix,
and the driver builds its stop from the run's status and that text.
The kind is persisted beside the run's status, in the run state the driver builds its stop from,
so a restarted driver reads it.
The transient kinds are two:
the gate's only failures are test packages over their time budget, and a memory-pressure stop.
The driver's landing hand-back rule asks the `landing-rerun` row before it hands back, reading that kind, never the reason text.
When the kind is transient and the row answers `lym`, the driver records the re-run in the run's records
and resumes the run once, so the landing gate runs again under the parent lock.
A second transient halt in the same Finalize visit, read from that record, is handed back as today;
so is every other kind, such as a gate runner crash, a gate config refusal, a spent fixer,
a moved remote ref, or a lock record that does not name the run.
So a re-run lands only when its gate reports no package over budget,
and a package over budget on both runs is handed back.
`ClassLanding`'s lym bound stays 0: the row's re-run is taken before the class's settle.
The re-run is a `lym-settle` event.

Rationale: `landing-lock-rerun-waste` halted on one package over budget under load, and the orch's plain resume landed it.
A budget-only halt under load is transient: the package ran within its budget once the load passed.
`landingshed`'s rule that such a halt gets no rerun, since cutting tests to a time is the writer's call,
changes at `full` to one re-run; a package over budget on both runs still goes back to the writer's call.
A busy parent lock is no halt, since `parentlock` waits, so rule 4's lock trigger never fires.
Bound: one re-run per Finalize visit, kept across a driver restart, and counted with the row's other halts,
so the third-halt severe class still fires.

### D6 — An unnamed writer block keeps the tackler; its hand-back carries a recommended option

No fresh-agent retry is added for a writer row blocked with class unnamed: the tackler already takes such a stop first,
and its hand-back is a scope choice a retry cannot clear.
The tackler's hand-back question names one recommended option first, with why, so the orch's wake settles in one call.

Rationale: `farm-dotnet-warm-tree`'s writer stopped on a missing farm restore; a fresh writer would have asked again.
The orch's call there was one of the tackler's options.

### D7 — At `full` the orch takes every call the table gives it and reports afterwards

The orch's autonomy text states that at `full` an `orch` cell, and a board call no row names, is taken without asking the operator,
and reported afterwards, never proposed.
The `profile-or-project` row covers taking an entry out of a project as well as giving it one,
and counts only when the project's chain sets autonomy or a triage key, as today.

Rationale: the operator named the `landlock-trial-binaries` question the weakness of `full`.

### D8 — `lym report convergence` shows slow orch settles; `lym report digest` shows wakes against batched lines

`lym report convergence` adds, per stop class, the stops the orch settled, how many took longer than `beam.halt_chase_min`,
read in the run's own worktree, and their median settle time, from the run records' stop-to-settle timing.
`lym report digest` counts, over its span and per event class,
the events that woke the orch and the lines D1's flush batched.
Each flush records one hub event naming the ids it reported.
An event of the span counts under its `class` field, and as batched or a wake by its `delivery` field.

Rationale: the operator sees where `full` still stops and what each wake cost, and can tune D1's keys from it.

### D9 — Calls that need no orch context go to the cold one-shot agents; the rest stay with the orch

The orch's calls at `full` are seated this way:

| Call | Seat | Model key |
|---|---|---|
| a review decision finding | the arbiter (D3) | `shed.arbiter` |
| a stop no rule names | the tackler (D6) | `shed.tackler` |
| triage of a batch of notes | the orch, on the `[dobby triage]` line (D10), until task `full-triage-agent` seats it | — |
| a hand-back the arbiter or tackler could not settle, a chase, a run notice | the orch | — |
| release order among tasks, projects, queue, cross-run conflicts, severe classification, the operator on Slack | the orch | — |

Rationale: a review decision finding and an unnamed stop read only their run's records,
so a cold agent settles them without a wake;
every other call reads the orch's view of running work, and a cold triage agent is left to a new task.

### D10 — A note full autonomy skips carries a flag; triage at `full` covers every note type

This decision carries the operator's added entry "Notes full autonomy skips, and who keeps the overview".
The board gains a skip flag on a note, holding the reason it was set.
Whoever assesses a note at `full`, the orch or a one-shot agent, may set the flag,
with a reason such as the note needing much manual input from the operator.
The dobby's triage batch at `full` leaves a flagged note out, so the note is not assessed again while the flag stands.
Triage at `full` takes enhancement and feature notes as well as bugs.
A one-shot agent acts within its settlement-table row and writes its why to the event record;
the orch keeps the overview across runs, of overlap, `depends_on`, account pacing and scope,
and reads D8's digest, where it may override a one-shot agent's call.

Rationale: many enhancement and feature notes end as not now, and assessing the same note at every triage is waste.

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

## Acceptance criteria

- D1: a dobby test at `full` with the default keys takes, inside one interval,
  two landings and two `lym-settle` events,
  and sees no landing notice and exactly one report mail listing all four;
  with `beam.orch_wake_batched` empty, each landing posts a notice at once; at `halts` the same landings each post a notice at once.
  The same test merges by replay another machine's line stamped before the last flush,
  and sees it in the next mail exactly once,
  and sees no event of another beam's run.
  When a flush's post fails once, the next flush lists its events.
  A run at `full` through `run_settings` under a dobby at `halts` has its landing listed in that dobby's next flush. Tier 0.
- D1: `configengine`'s check refuses `hand-back` or `chase` in `beam.orch_wake_batched`. Tier 0.
- D2: the settlement table answers the new rows as D2's table gives them,
  and the overview's autonomy block matches the renderer (the existing renderer test holds it). Tier 0.
- D3: a broad arbiter test at `full` on a cause-`decision` escalation
  whose finding the record does not settle files the decision note.
  With no fixer work, no open BLOCKING finding and a green gate,
  it records `accept`, consumes `verdict: resume` and resumes the run;
  with fixer work, it records `continue --in-scope`; at `halts` the same stop hands on.
  On a cause-`budget` escalation at the hard cap whose segment holds a grant,
  the arbiter records `continue` below the raised cap, with `--in-scope` for its decision-class finding. Tier 0.
- D4: a circling verb test admits `--in-scope` on a cause-`budget` escalation at the hard cap whose segment holds a grant,
  and refuses it on one without a grant. Tier 0.
- D4 and D5: one broad driver-rule test at `full` covers: the hard cap with an open BLOCKING finding grants one round,
  the circling continue at the old cap passes, and the raised cap's stop is an `operator-step` severe halt;
  the granted stop goes to the arbiter, not to the operator;
  a landing halt of a transient kind is re-run once, and a second transient halt is handed back;
  a landing halt of a spent fixer is handed back at once; a driver restarted after a grant or a re-run grants no second.
  At `halts` each of those stops is handed back as today. Tier 0.
- D8: a convergence test over recorded run fixtures reports, per stop class, the orch-settled stops, the count over
  `beam.halt_chase_min` and the median settle time. Tier 0.
- D8: a digest test over a span where one landing woke the orch at `halts` and one was batched at `full`
  counts one wake and one batched line in class `landing`. Tier 0.
- Review: D3: `contracts/stencils/loom/loom-template-arbiter.md` gives the arbiter at `full` the ruling and the note,
  both closing verbs below the hard cap, `continue --in-scope` for fixer work and `accept` for none,
  and `accept` at the hard cap;
  it lists D3's hand-on cases,
  and gives it D4's ruling at an escalation at the hard cap whose segment holds a grant, of any cause.
- Review: D5: `internal/landingshed/doc.go`'s budget-only paragraph says a run at `full` takes one re-run.
- Review: D6: `contracts/stencils/shed/shed-template-tackler.md` asks the hand-back question to name a recommended option first.
- Review: D7: `contracts/orchrole/role-autonomy.md` says an `orch` cell at `full` is taken and reported afterwards, never asked,
  and the `profile-or-project` row's text covers taking an entry out of a project.
- D10: a dobby test at `full` leaves a note carrying the skip flag out of its triage batch,
  and takes an enhancement note and a feature note into it. Tier 0.
- Review: D9: `contracts/orchrole/role-autonomy.md` seats the calls as D9's table gives them.
- Review: D1: `docs/overview.md` and `internal/dobbyengine/doc.go` describe the report flush and its keys.

## Notes for the plan writer

- Triage's cadence and tick record in `internal/dobbyengine/triage.go` are the model for the flush and its mark.
