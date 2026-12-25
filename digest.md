# Hub digest

The important events of the 24 hours up to 2026-12-25T21:03:02Z UTC, newest first, grouped by entry.
It is rendered from `_lym/events/hub-events.jsonl` on every change of the record and is overwritten.

## farm-gate-unrestored-local

- 12-25 21:03 settle by ly:orch: hold lift, because The bench on Septim is in its last seconds and every CPU limit is undone
- 12-25 20:49 settle by ly:orch: hold: Farm bench of one CCD against the other on the operator's order; the orch lifts it when the bench ends, because The bench holds Septim to 16 CPUs, which slows this run's gates and can stop it on false CPU costs
- 12-25 20:49 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-25 20:47 run-start by ly:DOBBY: started the run's first pass
- 12-25 20:40 board-write by ly:orch: changed T4 farm-gate-unrestored-local: released, status draft → none, because Draft offer 59d736028901; read the body, no operator hold
- 12-25 20:40 board-write by ly:orch: changed T4 farm-gate-unrestored-local: body, brief, depends_on, title, touches; merged T2 farm-nuget-audit-offline into farm-gate-unrestored-local, because Draft offer 59d736028901: the audit fix is one setting in the same area, too small for a run of its own
- 12-25 20:21 board-write by ly:triage: changed T4 farm-gate-unrestored-local: body, handle B2 → T4, kind note → task, labels, profile none → solid, recipe none → darn, status none → draft, title, touches; merged B3 dotnet-workload-check-local-gate into farm-gate-unrestored-local; merged B5 farm-build-errors-last-only into farm-gate-unrestored-local, because notes farm-gate-unrestored-local, dotnet-workload-check-local-gate and farm-build-errors-last-only bundled: their fixes share internal/gatecli (bundling rule); bug type gives darn

## batch-gate-lock-file-halt

- 12-25 21:02 settle by ly:orch: hold lift, because The bench on Septim is in its last seconds and every CPU limit is undone
- 12-25 20:47 settle by ly:orch: hold: Farm bench of one CCD against the other on the operator's order; the orch lifts it when the bench ends, because The bench holds Septim to 16 CPUs, which slows this run's gates and can stop it on false CPU costs
- 12-25 20:47 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-25 20:40 run-start by ly:DOBBY: started the run's first pass
- 12-25 20:40 board-write by ly:orch: changed T1 batch-gate-lock-file-halt: released, status draft → none, because Draft offer 59d736028901; read the body, no operator hold
- 12-25 20:21 board-write by ly:triage: changed T1 batch-gate-lock-file-halt: handle B1 → T1, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because note batch-gate-lock-file-halt alone in internal/landingshed; bug type gives darn

## T8 farm-cpu-baseline-noise

- 12-25 20:58 board-write by ly:orch: changed T8 farm-cpu-baseline-noise: body, brief, title, because The bench of 2026-12-25 shows the cause and that a limit in Linux removes it
- 12-25 20:10 board-write by ly:orch: changed T8 farm-cpu-baseline-noise: body, because A timing test failed under the same CPU limit, and two more stops came
- 12-25 20:02 board-write by ly:triage: changed T8 farm-cpu-baseline-noise: handle B1 → T8, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because triage of farm-cpu-baseline-noise: a bug note becomes a darn task; solid since it changes which cost rises the gate records and reports
- 12-25 20:02 board-write by ly:orch: created B1 farm-cpu-baseline-noise (note), because Two runs stopped on it on 2026-12-25; gaming mode will cause it by design

## T7 dotnet-all-targets-one-project

- 12-25 20:40 board-write by ly:orch: changed T7 dotnet-all-targets-one-project: released, status draft → none, because Draft offer 59d736028901; read the body, no operator hold
- 12-25 20:40 board-write by ly:orch: changed T7 dotnet-all-targets-one-project: depends_on, because Draft offer 59d736028901: all three change internal/gatecli
- 12-25 20:29 board-write by ly:triage: changed T7 dotnet-all-targets-one-project: handle B1 → T7, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because lone bug note dotnet-all-targets-one-project made a darn task by lym board entry-types; solid since a whole run split per project changes the green record

## csharp-runs

- 12-25 20:40 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-25 18:02 settle by ly:AUTONOMY: offered the draft offer of csharp-runs in one batched draft-offer item, because its entries stood unchanged for the quiet window
- 12-25 17:51 board-write by ly:orch: created P5 csharp-runs (project), because operator 2026-12-25: put the rest on the board, tidy it, make the larger things projects and remove finished projects

## T9 land-pull-in-flight-landing

- 12-25 20:24 board-write by ly:orch: changed T9 land-pull-in-flight-landing: body, because A second run halted the same way four minutes later
- 12-25 20:22 board-write by ly:triage: changed T9 land-pull-in-flight-landing: handle B1 → T9, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because Triage of note land-pull-in-flight-landing: a bug becomes a darn task, solid for the data risk in the pull rule; no other listed note shares its packages
- 12-25 20:21 board-write by ly:orch: created B1 land-pull-in-flight-landing (note), because Seen on auto-button-inherit on 2026-12-25; it stops runs that land close together

## weave-batch-gate-parent-merge

- 12-25 20:24 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-25 20:24 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-25 19:28 run-start by ly:DOBBY: started the run's first pass
- 12-25 18:25 board-write by ly:triage: changed T10 weave-batch-gate-parent-merge: released, status draft → none, because triage release of the weaver bundle
- 12-25 18:25 board-write by ly:triage: changed T10 weave-batch-gate-parent-merge: depends_on, because the listed waits of weave-batch-gate-parent-merge on the tasks from the gate notes, now one bundle
- 12-25 18:25 board-write by ly:triage: changed T10 weave-batch-gate-parent-merge: body, handle E4 → T10, issues, kind note → task, labels, profile none → solid, recipe none → darn, status none → draft, title, touches; merged B5 weave-verify-stop-no-cause into weave-batch-gate-parent-merge, because triage bundle of the two weaver notes, whose fixes share weaverengine: darn solid

## dotnet-gate-several-projects

- 12-25 20:23 run-start by ly:DOBBY: started the run's first pass
- 12-25 19:27 board-write by ly:orch: changed T6 dotnet-gate-several-projects: released, status draft → none, because Plain fault from the C# run trial, released under the operator's order to work on alone
- 12-25 19:27 board-write by ly:orch: created T6 dotnet-gate-several-projects (task), because Fault 2 of the C# run trial; waits because both change internal/gatecli

## T11 tackler-empty-trace-markers

- 12-25 20:22 board-write by ly:triage: changed T11 tackler-empty-trace-markers: handle B4 → T11, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because Triage of note tackler-empty-trace-markers: a bug becomes a darn task, light as an ordinary change; no other listed note shares its packages
- 12-25 20:21 board-write by ly:orch: created B4 tackler-empty-trace-markers (note), because Seen in the drive report of auto-button-inherit on 2026-12-25

## T2 farm-nuget-audit-offline

- 12-25 20:21 board-write by ly:triage: changed T2 farm-nuget-audit-offline: handle B4 → T2, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because note farm-nuget-audit-offline alone in internal/langtable; bug type gives darn

## auto-button-inherit

- 12-25 20:20 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-25 20:20 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-25 20:10 settle by ly:orch: resume, because Budget finding settled as farm noise
- 12-25 20:10 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-25 20:10 settle by ly:orch: goto Finalize, because The hubgeom CPU finding is farm noise; the rise is stated
- 12-25 20:10 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-25 20:10 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-25 20:10 knock-off by ly:DOBBY: knock-off auto-button-inherit Finalize/20261225T201007.056241716Z-4: blocked at Finalize, class landing, halt 3 at this row; lym settled what its bounds allow and handed the halt back; waiting: landing stop: landing gate's only failures are test packages over their time budget, their cost baseline or their merge base's test count: github.com/Knatte18/loomyard/internal/hubgeom; the change und; way forward: reply here with how to settle it
- 12-25 20:01 settle by ly:orch: resume, because Budget findings settled as farm noise
- 12-25 20:01 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-25 20:01 settle by ly:orch: goto Finalize, because The budget findings are farm noise; the rise is stated
- 12-25 20:00 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-25 20:00 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-25 19:57 settle by lym: driver landing-rerun at blocked of Finalize: a landing halt of a transient kind, the first of its row's visit and short of the row's knock-off: re-run the landing once
- 12-25 19:57 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-25 19:26 run-start by ly:DOBBY: started the run's first pass
- 12-25 19:26 board-write by ly:orch: changed T2 auto-button-inherit: released, status draft → none, because The operator released it in chat on 2026-12-25
- 12-25 19:26 board-write by ly:orch: changed T2 auto-button-inherit: body, because The operator released the task on 2026-12-25, so its hold no longer applies
- 12-25 19:15 board-write by ly:orch: changed T2 auto-button-inherit: body, because the operator chose brackets over a lighter colour
- 12-25 19:14 board-write by ly:orch: changed T2 auto-button-inherit: body, because the operator decided how an inherited level looks
- 12-25 18:41 board-write by ly:orch: changed T2 auto-button-inherit: body, project none → goal-driven-projects, because the operator lets all but the study stand until tomorrow
- 12-25 18:38 board-write by ly:orch: created T2 auto-button-inherit (task), because the operator decided on 2026-12-25 that every orch has the auto button with off, on and inherit

## T4 run-note-default-project

- 12-25 20:17 board-write by operator: removed T4 run-note-default-project
- 12-25 20:07 settle by lym: driver landing-rerun at blocked of Finalize: a landing halt of a transient kind, the first of its row's visit and short of the row's knock-off: re-run the landing once
- 12-25 20:07 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-25 19:27 board-write by ly:orch: changed T4 run-note-default-project: released, status draft → none, because Draft offer 1ad6a3858331: its body records no operator hold and no open task shares its paths
- 12-25 19:27 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-25 19:15 board-write by ly:orch: created T4 run-note-default-project (task), because the operator decided on 2026-12-25 that findings go to the right project at once, in all projects

## T1 report-subdirectory-anchor

- 12-25 20:10 board-write by operator: removed T1 report-subdirectory-anchor
- 12-25 20:01 settle by ly:orch: resume, because The CPU finding is farm noise; ruled so
- 12-25 20:00 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-25 20:00 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-25 20:00 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-25 20:00 settle by arbiter: driver spawn at blocked of Code-Burler-Fix: arbiter spawned, to attempt-1
- 12-25 19:59 settle by tackler: driver spawn at blocked of Code-Burler-Fix: tackler spawned, to attempt-1
- 12-25 19:27 board-write by ly:orch: changed T1 report-subdirectory-anchor: released, status draft → none, because Plain fault from the C# run trial, released under the operator's order to work on alone
- 12-25 19:27 board-write by ly:orch: created T1 report-subdirectory-anchor (task), because Fault 1 of the C# run trial

## several-languages-research

- 12-25 20:10 settle by ly:RELAY: relayed the answerer's answer to question #11694 to ly:several-languages-research:darn, because the answerer answered within the run's records
- 12-25 20:10 settle by ly:RELAY: started an answerer for question #11694 from ly:several-languages-research:darn, because an answerer reads the run's records before its question reaches the orch
- 12-25 20:08 run-start by ly:DOBBY: started the run's first pass
- 12-25 20:08 board-write by ly:orch: changed T9 several-languages-research: released, status draft → none, because Asked for by the operator in chat on 2026-12-25
- 12-25 20:07 board-write by ly:orch: created T9 several-languages-research (task), because The operator asked for research before hub-several-languages becomes a task (2026-12-25)

## F4 hub-several-languages

- 12-25 20:08 board-write by ly:orch: changed F4 hub-several-languages: depends_on, because The study comes first
- 12-25 20:08 board-write by ly:orch: changed F4 hub-several-languages: parked, because Parked on the operator's order
- 12-25 20:07 board-write by ly:orch: created F4 hub-several-languages (note), because The operator said yes in chat on 2026-12-25 to a note of its own that sandbox-repos-merge waits on

## F2 sandbox-repos-merge

- 12-25 20:07 board-write by ly:orch: changed F2 sandbox-repos-merge: body, because The question of several languages is its own note now
- 12-25 20:07 board-write by ly:orch: changed F2 sandbox-repos-merge: depends_on, because One sandbox hub for several languages needs a hub that supports them; agreed by the operator on 2026-12-25
- 12-25 19:59 board-write by ly:orch: created F2 sandbox-repos-merge (note), because The operator asked for the note and for it to be parked

## csharp-farm-trial

- 12-25 20:03 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-25 20:03 settle by ly:RELAY: relayed the answerer's answer to question #11685 to ly:csharp-farm-trial:darn, because the answerer answered within the run's records
- 12-25 20:02 settle by ly:RELAY: started an answerer for question #11685 from ly:csharp-farm-trial:darn, because an answerer reads the run's records before its question reaches the orch
- 12-25 19:59 settle by ly:RELAY: batched the held-turn notice #11674 of ly:csharp-farm-trial:darn, because its last question was answered at 2026-12-25T19:59:01Z and it has posted nothing since
- 12-25 19:59 settle by ly:RELAY: relayed ly:orch's answer to question #11671 to ly:csharp-farm-trial:darn, because the orch answered the forward of the question
- 12-25 19:58 settle by ly:RELAY: handed question #11671 on to ly:orch, because the answerer escalated: The question asks the orch to run a verb that changes a hub, which the answerer may not run and no record entry can answer in words (cases: a view across runs, and doubt). Please run, from /home/knatte/Code/lym-csharp-LYMHUB/lym-csharp/dotnet: lym fabric add farm-trial-scratch, then tell ly:csharp-farm-trial:darn when it is there. The run's record grants the worktree: under "## The trial", the writer "may write that hub's config and board, release tasks there and make a throwaway worktree there with `lym fabric add`." The asker reports that the verb refuses a task session there and names the orch as the one to run it. The hub /home/knatte/Code/lym-csharp-LYMHUB holds no farm-trial-scratch worktree when this was written. The asker says it will change files there, never commit, and ask for removal when the trial is done, and that it releases the four package tasks in cs meanwhile.
- 12-25 19:58 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-25 19:57 settle by ly:RELAY: started an answerer for question #11671 from ly:csharp-farm-trial:darn, because an answerer reads the run's records before its question reaches the orch
- 12-25 19:54 run-start by ly:DOBBY: started the run's first pass
- 12-25 19:54 board-write by ly:orch: changed T7 csharp-farm-trial: released, status draft → none, because Asked for by the operator in chat on 2026-12-25
- 12-25 19:54 board-write by ly:orch: created T7 csharp-farm-trial (task), because The operator asked for C# to be tested on the farm, preferably with NuGet packages (2026-12-25)

## U4 septim-gaming-mode-setup

- 12-25 19:28 board-write by ly:orch: changed U4 septim-gaming-mode-setup: body, because The landed wsl-lan-announce lists hand checks no note asked for; board tidy 20261225T192651Z
- 12-25 18:22 board-write by ly:triage: changed U4 septim-gaming-mode-setup: triage_skip, because septim-gaming-mode-setup is type user, which lym board entry-types never makes a task, and its steps need the operator
- 12-25 18:22 board-write by ly:orch: created U4 septim-gaming-mode-setup (note), because operator 2026-12-25: what needs their manual input goes in as user notes for tomorrow

## P2 goal-driven-projects

- 12-25 19:28 board-write by ly:orch: changed P2 goal-driven-projects: body, because The study has landed; board tidy 20261225T192651Z
- 12-25 18:52 settle by ly:AUTONOMY: offered the draft offer of goal-driven-projects in one batched draft-offer item, because its entries stood unchanged for the quiet window
- 12-25 18:40 board-write by ly:orch: created P2 goal-driven-projects (project), because the operator ordered a project for goal-driven work on 2026-12-25

## F2 csharp-run-trial-decisions

- 12-25 19:27 board-write by ly:orch: removed F2 csharp-run-trial-decisions, because Its two faults are the tasks report-subdirectory-anchor and dotnet-gate-several-projects; gate.farm.peers is retired on main, so its third question falls away with the next deploy

## T5 septim-six-gates

- 12-25 19:04 board-write by ly:orch: changed T5 septim-six-gates: parked, because the operator asked to park it so that auto does not offer it
- 12-25 17:51 board-write by ly:orch: created T5 septim-six-gates (task), because operator 2026-12-25: put the rest on the board, tidy it, make the larger things projects and remove finished projects

## T3 run-fault-trial

- 12-25 19:04 board-write by ly:orch: changed T3 run-fault-trial: parked, because the operator asked to park it so that auto does not offer it
- 12-25 18:33 board-write by ly:orch: changed T3 run-fault-trial: depends_on, because the trial tests these fixes, so they land first
- 12-25 17:51 board-write by ly:orch: changed T3 run-fault-trial: touches, because name the report file, so it does not overlap other studies
- 12-25 17:51 board-write by ly:orch: created T3 run-fault-trial (task), because operator 2026-12-25: put the rest on the board, tidy it, make the larger things projects and remove finished projects

## unattended-nights

- 12-25 19:03 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-25 18:52 settle by ly:AUTONOMY: offered the draft offer of unattended-nights in one batched draft-offer item, because its entries stood unchanged for the quiet window
- 12-25 18:02 settle by ly:AUTONOMY: offered the draft offer of unattended-nights in one batched draft-offer item, because its entries stood unchanged for the quiet window
- 12-25 17:51 board-write by ly:orch: changed P3 unattended-nights: body, because operator 2026-12-25: put the rest on the board, tidy it, make the larger things projects and remove finished projects
- 12-25 16:33 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-25 11:26 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row

## intake-start-cut-off

- 12-25 18:52 run-start by ly:DOBBY: started the run's first pass
- 12-25 18:52 board-write by ly:orch: changed T1 intake-start-cut-off: released, status draft → none, because draft offer 30bc27ec5f47: no operator hold in its body; the other drafts of its project are held by the operator, so it is released alone
- 12-25 18:22 board-write by ly:triage: changed T1 intake-start-cut-off: handle B1 → T1, kind note → task, labels, profile none → solid, recipe none → darn, status none → draft, touches, because B1 intake-start-cut-off alone, a bug note, so a darn task by lym board entry-types; solid since the fault may lie in the shared agent start
- 12-25 18:22 board-write by ly:orch: created B1 intake-start-cut-off (note), because found when the operator stopped the call; worked around by hand

## farm-refusal-hides-guard-step

- 12-25 18:48 run-start by ly:DOBBY: started the run's first pass
- 12-25 18:25 board-write by ly:triage: changed T9 farm-refusal-hides-guard-step: released, status draft → none, because triage release of the gate bundle
- 12-25 18:25 board-write by ly:triage: changed T9 farm-refusal-hides-guard-step: depends_on, because the listed wait of the farm notes on wsl-lan-announce; waits on the weaver bundle would close a cycle
- 12-25 18:24 board-write by ly:triage: changed T9 farm-refusal-hides-guard-step: body, handle B3 → T9, issues, kind note → task, profile none → solid, recipe none → darn, status none → draft, title, touches; merged B4 sleep-seconds-noise-fails-gate into farm-refusal-hides-guard-step; merged B1 card-gate-skips-file-length into farm-refusal-hides-guard-step; merged B6 farm-build-mismatch-fails-gate into farm-refusal-hides-guard-step; merged B7 cold-fixer-edits-unreported into farm-refusal-hides-guard-step; merged B8 farm-compiler-panic-fails-gate into farm-refusal-hides-guard-step, because triage bundle of the six gate notes, whose fixes share the gate packages: darn solid

## F1 project-goal

- 12-25 18:41 board-write by ly:orch: changed F1 project-goal: status draft → none, because the operator ordered the study released now, and a note carries no draft status
- 12-25 18:41 board-write by ly:orch: changed F1 project-goal: body, handle T11 → F1, kind task → note, labels, project none → goal-driven-projects, because the operator wants this as a feature note in the project, to be planned later
- 12-25 18:41 board-write by ly:orch: changed T11 project-goal: depends_on, because the design is planned from the study
- 12-25 18:38 board-write by ly:orch: changed T11 project-goal: depends_on, because a goal project needs auto set for its own beam
- 12-25 18:36 board-write by ly:orch: changed T11 project-goal: body, because the operator settled where bugs go, what follows an empty project and that auto must hold for the project alone
- 12-25 18:32 board-write by ly:orch: created T11 project-goal (task), because operator 2026-12-25: draft it, so that it does not start by itself

## goal-driven-research

- 12-25 18:41 run-start by ly:DOBBY: started the run's first pass
- 12-25 18:41 board-write by ly:orch: changed T7 goal-driven-research: released, status draft → none, because the operator ordered the study released now, and a note carries no draft status
- 12-25 18:41 board-write by ly:orch: created T7 goal-driven-research (task), because the operator ordered this study on 2026-12-25

## stencil-mail-lists-all-names

- 12-25 18:37 run-start by ly:DOBBY: started the run's first pass
- 12-25 18:25 board-write by ly:triage: changed T8 stencil-mail-lists-all-names: released, status draft → none, because triage release of the darn task from stencil-mail-lists-all-names
- 12-25 18:25 board-write by ly:triage: changed T8 stencil-mail-lists-all-names: depends_on, because the listed waits of stencil-mail-lists-all-names on the tasks from edit-trailing-space and burler-fix-halt-no-cause
- 12-25 18:24 board-write by ly:triage: changed T8 stencil-mail-lists-all-names: handle E3 → T8, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because triage of stencil-mail-lists-all-names: a lone enhancement note becomes a darn light task

## T7 burler-fix-halt-no-cause

- 12-25 18:25 board-write by ly:triage: changed T7 burler-fix-halt-no-cause: released, status draft → none, because triage release of the darn task from burler-fix-halt-no-cause: no waits
- 12-25 18:24 board-write by ly:triage: changed T7 burler-fix-halt-no-cause: handle B2 → T7, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because triage of burler-fix-halt-no-cause: a lone bug note becomes a darn light task

## edit-trailing-space

- 12-25 18:25 run-start by ly:DOBBY: started the run's first pass
- 12-25 18:25 board-write by ly:triage: changed T2 edit-trailing-space: released, status draft → none, because triage release of the darn task from edit-trailing-space: no waits
- 12-25 18:24 board-write by ly:triage: changed T2 edit-trailing-space: handle E2 → T2, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because triage of edit-trailing-space: a lone enhancement note becomes a darn light task

## wsl-lan-announce

- 12-25 18:22 run-start by ly:DOBBY: started the run's first pass
- 12-25 18:21 board-write by ly:orch: changed T4 wsl-lan-announce: released, status draft → none, because operator 2026-12-25: do the rest, what needs no manual step of theirs
- 12-25 18:21 board-write by ly:orch: changed T4 wsl-lan-announce: body, because operator 2026-12-25: do the rest, what needs no manual step of theirs
- 12-25 17:51 board-write by ly:orch: changed T4 wsl-lan-announce: body, because operator 2026-12-25: put the rest on the board, tidy it, make the larger things projects and remove finished projects
- 12-24 22:10 board-write by ly:orch: changed T4 wsl-lan-announce: depends_on, because The operator, 2026-12-24: merge the four remaining comment parts into two about equal ones, one per account

## csharp-run-trial

- 12-25 18:21 run-start by ly:DOBBY: started the run's first pass
- 12-25 18:21 board-write by ly:orch: changed T6 csharp-run-trial: released, status draft → none, because operator 2026-12-25: do the rest, what needs no manual step of theirs
- 12-25 18:21 board-write by ly:orch: changed T6 csharp-run-trial: body, because operator 2026-12-25: do the rest, what needs no manual step of theirs
- 12-25 17:51 board-write by ly:orch: changed T6 csharp-run-trial: touches, because name the report file, so it does not overlap other studies
- 12-25 17:51 board-write by ly:orch: created T6 csharp-run-trial (task), because operator 2026-12-25: put the rest on the board, tidy it, make the larger things projects and remove finished projects

## T2 farm-gaming-mode

- 12-25 18:08 board-write by operator: removed T2 farm-gaming-mode
- 12-25 17:44 settle by ly:RELAY: relayed ly:orch's answer to question #11644 to ly:farm-gaming-mode:darn, because the orch answered the forward of the question
- 12-25 17:44 settle by ly:RELAY: handed question #11644 on to ly:orch, because the answerer escalated: The darn asks for one more check on Septim, a PowerShell run it may not make itself. The entry's "Check first" section states: "Only the operator's machine Septim can show this. Ask the parent for it: the parent runs commands there, and a run may not." This needs another machine, so it is the parent's to run or refuse, not the answerer's. The request: copy /home/knatte/Code/loomyard-LYMHUB/farm-gaming-mode/.scratch/farm.ps1 and /home/knatte/Code/loomyard-LYMHUB/farm-gaming-mode/.scratch/gaming-check.ps1 to one directory on Septim; with WSL running, run in an elevated Windows PowerShell 5.1 "powershell -NoProfile -ExecutionPolicy Bypass -File gaming-check.ps1"; send the darn (ly:farm-gaming-mode:darn) the whole output. farm.ps1 itself is not to be run. The change is committed as 98d4c0443, and the darn says none of its PowerShell has run on Windows. By the darn's account and the script's header, the check turns nothing on or off and calls no lym, but it sets the CPU preference of vmmemWSL and ends with it cleared, so Process Lasso's rule may need a moment, or a WSL restart, to take hold again.
- 12-25 17:44 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-25 17:44 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-25 17:44 settle by ly:RELAY: batched the held-turn notice #11646 of ly:farm-gaming-mode:darn, because an answerer works on its question #11644
- 12-25 17:43 settle by ly:RELAY: started an answerer for question #11644 from ly:farm-gaming-mode:darn, because an answerer reads the run's records before its question reaches the orch
- 12-25 17:36 settle by ly:RELAY: relayed ly:orch's answer to question #11637 to ly:farm-gaming-mode:darn, because the orch answered the forward of the question
- 12-25 17:34 settle by ly:RELAY: handed question #11637 on to ly:orch, because the answerer escalated: The run asks for a probe to be run on Septim and its whole output sent back. The records give no result and leave the run no way to get one itself: the entry's "Check first" and the decision record say "Only the operator's machine Septim can show this. Ask the parent for it: the parent runs commands there, and a run may not." This needs the parent to act on another machine, which an answerer cannot do (a view across runs, and doubt). The probe is /home/knatte/Code/loomyard-LYMHUB/farm-gaming-mode/.scratch/cpuset-probe.ps1, and the asker's three steps are: (1) pause Process Lasso's vmmemwsl rule, or exit Process Lasso and its governor; (2) in WSL on Septim, with no gate run on the farm, run for i in $(seq 32); do timeout 90 sh -c 'while :; do :; done' & done; wait ; (3) while the loops run, in Windows PowerShell started as administrator, run powershell -NoProfile -ExecutionPolicy Bypass -File cpuset-probe.ps1 . The asker needs to know whether Set and Clear say OK, whether load keeps to CPUs 0-7 while set, and whether it spreads over every CPU after the clear; Process Lasso's rule goes back on afterwards. The records do not say who may pause the Process Lasso rule: they only say the operator removes it once the feature is in place, so pausing it for the test may need the operator's consent. From reading the probe: it has no finally block, so an error after "Set: OK" and before "Clear" leaves the preference set on vmmemWSL; check that "Clear: OK" is printed.
- 12-25 17:34 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-25 17:34 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-25 17:34 settle by ly:RELAY: batched the held-turn notice #11638 of ly:farm-gaming-mode:darn, because an answerer works on its question #11637
- 12-25 17:34 settle by ly:RELAY: started an answerer for question #11637 from ly:farm-gaming-mode:darn, because an answerer reads the run's records before its question reaches the orch
- 12-25 17:32 run-start by ly:DOBBY: started the run's first pass
- 12-25 17:12 board-write by ly:orch: changed T2 farm-gaming-mode: released, status draft → none, because The operator said on 2026-12-25 that we do it, as one general list
- 12-25 17:12 board-write by ly:orch: created T2 farm-gaming-mode (task), because The operator chose a gaming mode with one general list per machine, on 2026-12-25

## peer-machines

- 12-25 18:02 settle by ly:AUTONOMY: offered the draft offer of peer-machines in one batched draft-offer item, because its entries stood unchanged for the quiet window
- 12-24 22:21 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row

## U3 laptop-join-through-neve

- 12-25 17:52 board-write by ly:triage: changed U3 laptop-join-through-neve: triage_skip, because note laptop-join-through-neve: the user type is never a task, and its steps need the operator and other machines
- 12-25 17:51 board-write by ly:orch: created U3 laptop-join-through-neve (note), because operator 2026-12-25: put the rest on the board, tidy it, make the larger things projects and remove finished projects

## P4 test-cut

- 12-25 17:51 board-write by ly:orch: removed P4 test-cut, because operator 2026-12-25: remove finished projects; no member is open and every planned part has landed

## U2 hub-view-walkthrough

- 12-25 17:51 board-write by ly:triage: changed U2 hub-view-walkthrough: triage_skip, because U2 is typed user, which lym board entry-types never makes a task
- 12-25 17:51 board-write by ly:orch: created U2 hub-view-walkthrough (note), because operator 2026-12-25: put the rest on the board, tidy it, make the larger things projects and remove finished projects

## P2 comment-rewrite

- 12-25 17:51 board-write by ly:orch: removed P2 comment-rewrite, because operator 2026-12-25: remove finished projects; no member is open and every planned part has landed
- 12-24 22:29 board-write by ly:orch: changed P2 comment-rewrite: body, brief, because The operator, 2026-12-24: split the doc round in two, one part per account
- 12-24 22:11 board-write by ly:orch: changed P2 comment-rewrite: brief, because The operator, 2026-12-24: merge the four remaining comment parts into two about equal ones, one per account
- 12-24 22:10 board-write by ly:orch: changed P2 comment-rewrite: body, because The operator, 2026-12-24: merge the four remaining comment parts into two about equal ones, one per account

## P6 hub-view-daily-use

- 12-25 17:51 board-write by ly:orch: created P6 hub-view-daily-use (project), because operator 2026-12-25: put the rest on the board, tidy it, make the larger things projects and remove finished projects

## farm-explicit-start

- 12-25 17:32 landing by ly:DOBBY: farm-explicit-start: landed as b1dd2acffeda
- 12-25 17:28 settle by ly:RELAY: dropped the run-watch item of farm-explicit-start, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-25 17:28 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-25 17:28 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-25 17:27 settle by arbiter: circling accept: Code-Bouncer round 1, because F8 ruled: the reading of WSL published source is the check the entry asks for. The arbiter read it again (microsoft/WSL at 0629695b): wsl.exe --list --running only enumerates the registered distributions and marks those already in the service running-instances table; it creates no instance and no VM. The code stays as it is. No fixer work is left, F1 is closed and the live gate is not red.
- 12-25 17:11 settle by ly:RELAY: closed the user note step-farm-explicit-star-2dd49603, because the run moved on from where its agent asked for the operator's step
- 12-25 17:06 settle by ly:RELAY: relayed ly:orch's answer to question #11624 to ly:farm-explicit-start:darn, because the orch answered the forward of the question
- 12-25 16:42 settle by ly:RELAY: handed question #11624 on to ly:orch, because the answerer escalated: The question asks for a step only the operator can take: turning the farm on at Septim by hand. The board entry farm-explicit-start states, under "Operator decision (2026-12-25)", that "The operator turns the farm on a Windows machine on by hand." The records name no other way to give the verify run a gate host, so settling the gate host another way is a choice for the orch or the operator. The asker waits for a reply once lym gate status shows a farm that takes runs, then hands off. The asker reports the change committed as 3461c36, lints clean and the change description valid, and only the verify run lacks a verdict.
- 12-25 16:42 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-25 16:42 settle by ly:RELAY: filed the user note step-farm-explicit-star-2dd49603 for farm-explicit-start, because a run agent asked for a step only the operator can take, and the board holds it until the run moves on
- 12-25 16:42 settle by ly:RELAY: started an answerer for question #11624 from ly:farm-explicit-start:darn, because an answerer reads the run's records before its question reaches the orch
- 12-25 16:33 run-start by ly:DOBBY: started the run's first pass
- 12-25 16:33 board-write by ly:orch: changed T1 farm-explicit-start: released, status draft → none, because Draft offer of unattended-nights: read the entry, no operator hold, and the operator chose the design on 2026-12-25
- 12-25 16:33 board-write by ly:orch: changed T1 farm-explicit-start: touches, because Name the paths of the Windows setup script and its doc before the release
- 12-25 16:21 board-write by ly:orch: changed T1 farm-explicit-start: body, because The operator chose one script that turns WSL and the farm on and off, now in place on Septim by hand
- 12-25 16:16 board-write by ly:orch: created T1 farm-explicit-start (task), because The operator wants to start the farm on Septim by hand only

## U3 septim-farm-on-for-t1

- 12-25 17:06 board-write by ly:orch: changed U3 septim-farm-on-for-t1: status none → done, because The operator turned the farm on, and lym gate status shows septim up
- 12-25 16:43 board-write by ly:triage: changed U3 septim-farm-on-for-t1: triage_skip, because U3 is a user-type note, which lym board entry-types never makes a task, and it waits on the operator acting on Septim
- 12-25 16:43 board-write by ly:orch: created U3 septim-farm-on-for-t1 (note), because Only the operator turns the farm on, and a run waits for it

## U2 step-farm-explicit-star-2dd49603

- 12-25 16:43 board-write by ly:triage: changed U2 step-farm-explicit-star-2dd49603: triage_skip, because note step-farm-explicit-star-2dd49603 is type user, which lym board entry-types never makes a task, and it waits on a manual operator step

## U2 septim-start-farm

- 12-25 15:50 board-write by ly:orch: changed U2 septim-start-farm: status none → done, because The operator started the farm, and lym gate status shows septim up with 6 slots
- 12-25 15:33 board-write by ly:triage: changed U2 septim-start-farm: triage_skip, because septim-start-farm is type user, which lym board entry-types never makes a task, and its work waits on another machine
- 12-25 15:33 board-write by ly:orch: created U2 septim-start-farm (note), because Only the operator can turn Septim on, and a landing waits for it

## farm-pair-watch-limit-decisions

- 12-25 15:31 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-25 11:54 settle by ly:RELAY: relayed the answerer's answer to question #11617 to ly:farm-pair-watch-limit-decisions:describe, because the answerer answered within the run's records
- 12-25 11:54 settle by ly:RELAY: started an answerer for question #11617 from ly:farm-pair-watch-limit-decisions:describe, because an answerer reads the run's records before its question reaches the orch
- 12-25 11:50 settle by arbiter: driver restep at blocked of Code-Burler-Fix: arbiter resume of the tackler's hand-back, to Code-Burler-Fix
- 12-25 11:50 settle by arbiter: driver spawn at blocked of Code-Burler-Fix: arbiter spawned, to attempt-1
- 12-25 11:47 settle by tackler: driver spawn at blocked of Code-Burler-Fix: tackler spawned, to attempt-1
- 12-25 11:39 settle by ly:RELAY: relayed ly:orch's answer to question #11603 to ly:farm-pair-watch-limit-decisions:darn, because the orch answered the forward of the question
- 12-25 11:39 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-25 11:39 settle by ly:orch: decision add: One repeat of the after call for gatecli, because The after figure came while a whole finalize gate ran on Septim, and the before figure came alone, so the two do not compare.
- 12-25 11:39 settle by ly:RELAY: handed question #11603 on to ly:orch, because the answerer escalated: The run's records do not grant a further timed call. The board entry asks only to "Say in the change description what `internal/gatecli` took before and after, from the gate's own test times", and the decision record has no decision, constraint or added entry that allows calls beyond the two the asker says are used. `lym gate timed-host-rule` says "A repeat counts among the calls the run is allowed to make, and one that would pass that limit is reported to the parent instead", so this goes to the parent. The request to hold other runs off the farm also needs a view across runs. If the repeat is granted, the rule gives `--host farm`, and times compare only between summary lines naming the same farm machine and the same `farm-throttled` mark. If it is refused, the asker proposes to report 27.6 s before and 44.5 s after, say the after run shared the machine, and claim no saving.
- 12-25 11:39 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-25 11:38 settle by ly:RELAY: started an answerer for question #11603 from ly:farm-pair-watch-limit-decisions:darn, because an answerer reads the run's records before its question reaches the orch
- 12-25 11:34 settle by ly:RELAY: relayed the answerer's answer to question #11601 to ly:farm-pair-watch-limit-decisions:darn, because the answerer answered within the run's records
- 12-25 11:34 settle by ly:RELAY: started an answerer for question #11601 from ly:farm-pair-watch-limit-decisions:darn, because an answerer reads the run's records before its question reaches the orch
- 12-25 11:31 run-start by ly:DOBBY: started the run's first pass
- 12-25 11:31 board-write by ly:orch: changed T2 farm-pair-watch-limit-decisions: released, status draft → none, because The operator said yes to both changes on 2026-12-25
- 12-25 11:31 board-write by ly:orch: changed T2 farm-pair-watch-limit-decisions: body, brief, handle F1 → T2, kind note → task, labels, profile none → light, status none → draft, title, touches, because The operator said yes on 2026-12-25 to both changes and to keeping two run slots on Septim

## U1 septim-memory-test

- 12-25 11:40 board-write by ly:orch: changed U1 septim-memory-test: body, title, because The .NET crash of 2026-12-25 was looked into: the same one happened on the old CPU, so the test is still due

## T1 hubview-port-test-flake

- 12-25 11:37 board-write by operator: removed T1 hubview-port-test-flake
- 12-25 11:26 run-start by ly:DOBBY: started the run's first pass
- 12-25 11:26 board-write by ly:orch: changed T1 hubview-port-test-flake: released, status draft → none, because Draft offer for unattended-nights: the body holds no operator hold, nothing overlaps internal/hubview, and the pair measurement has landed
- 12-25 11:14 board-write by ly:triage: changed T1 hubview-port-test-flake: handle B1 → T1, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because triage of note B1: a bug note becomes a darn task of profile light under the by-type rule, a group of one
- 12-25 11:14 board-write by ly:orch: created B1 hubview-port-test-flake (note), because Seen in the 32-thread measurement on Septim

## farm-pair-watch-limit

- 12-25 11:14 run-start by ly:DOBBY: started the run's first pass
- 12-25 11:14 board-write by ly:orch: changed T3 farm-pair-watch-limit: released, status draft → none, because A pair of gates must pass at 32 threads before two run slots on Septim can be trusted
- 12-25 11:14 board-write by ly:orch: created T3 farm-pair-watch-limit (task); merged F1 farm-new-cpu-ga-cab072-decisions into farm-pair-watch-limit; merged F2 farm-32-threads-632a75-decisions into farm-pair-watch-limit, because Both notes ask about the pair, the slot count and internal/gatecli; one research task answers them after the watch limit was raised

## farm-32-threads-gate-times

- 12-25 11:14 landing by ly:DOBBY: farm-32-threads-gate-times: landed as e3c39d5057cc
- 12-25 11:13 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-25 10:59 settle by ly:RELAY: relayed the answerer's answer to question #11592 to ly:farm-32-threads-gate-times:darn, because the answerer answered within the run's records
- 12-25 10:59 settle by ly:RELAY: batched the held-turn notice #11593 of ly:farm-32-threads-gate-times:darn, because an answerer works on its question #11592
- 12-25 10:59 settle by ly:RELAY: started an answerer for question #11592 from ly:farm-32-threads-gate-times:darn, because an answerer reads the run's records before its question reaches the orch
- 12-25 10:57 run-start by ly:DOBBY: started the run's first pass
- 12-25 10:57 board-write by ly:orch: changed T2 farm-32-threads-gate-times: released, status draft → none, because The operator chose 32 threads and was told a new measurement follows
- 12-25 10:57 board-write by ly:orch: created T2 farm-32-threads-gate-times (task), because The operator chose 32 threads for WSL on Septim on 2026-12-25 and wants to know what they give

## T1 farm-new-cpu-gate-times

- 12-25 11:14 board-write by operator: removed T1 farm-new-cpu-gate-times
- 12-25 10:56 landing by ly:DOBBY: farm-new-cpu-gate-times: landed as 1dd28a628094
- 12-25 10:56 settle by ly:RELAY: closed the user note step-farm-new-cpu-gate-45e14ae7, because the run moved on from where its agent asked for the operator's step
- 12-25 10:55 settle by ly:RELAY: batched the held-turn notice #11588 of ly:farm-new-cpu-gate-times:darn, because its last question was answered at 2026-12-25T10:55:27Z and it has posted nothing since
- 12-25 10:55 settle by ly:RELAY: relayed ly:orch's answer to question #11585 to ly:farm-new-cpu-gate-times:darn, because the orch answered the forward of the question
- 12-25 10:54 settle by ly:RELAY: handed question #11585 on to ly:orch, because the answerer escalated: The records do not say whether the 16-thread limit on Septim has been raised, and they leave that to the parent's word (decision record, "Septim gives WSL 16 of its 32 threads": "Only if the parent says it has, run the same calls once more as the 32-thread round"; "Run the 16-thread pair again, together": "the 32-thread round still waits for the parent's word that the limit is raised"). Answering needs a view outside the run (the farm machine's state, and the operator's decision to raise the limit). If the parent answers yes, the recorded terms apply: the same calls, at most 10 plus 2 repeats, with the pair started together from one foreground command. Otherwise the report goes out with the 16-thread round alone and the limit as the first next step.
- 12-25 10:54 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-25 10:54 settle by ly:RELAY: started an answerer for question #11585 from ly:farm-new-cpu-gate-times:darn, because an answerer reads the run's records before its question reaches the orch
- 12-25 10:51 settle by ly:RELAY: relayed ly:orch's answer to question #11578 to ly:farm-new-cpu-gate-times:darn, because the orch answered the forward of the question
- 12-25 10:51 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-25 10:50 settle by ly:orch: decision add: Run the 16-thread pair again, together, because The entry asks what two slots at once give, and the first pair ran in sequence, so that figure is missing. The entry also asks to confirm the trees from the records, and no lym verb reports the field.
- 12-25 10:50 settle by ly:RELAY: handed question #11578 on to ly:orch, because the answerer escalated: Question 1 needs the parent's own word, which the records do not hold: the decision record's "Added after Discussion (parent, 2026-12-25)" entry says "report its figures to the parent and ask whether the limit has been raised. Only if the parent says it has, run the same calls once more as the 32-thread round". The figures in the question are that report. Raising the limit is the operator's decision (same entry, Rationale), and neither the record nor the support log says it has happened. If it has not, the same entry says to write the report with the 16-thread round alone and name the limit as the first next step. Question 2 (run the 16-thread pair again, 2 calls) is also for the parent: the board entry asks for "one pair of calls started together, one per commit, to show what two slots at once give", and the asker says the pair ran one after the other, so that figure is missing. But the entry caps the calls at "at most 10 calls in all, plus at most 2 repeats for a call that ended with no verdict or ran on another host", all 10 are used, and a pair that ran in sequence is neither case, so allowing it goes beyond what is written. If the parent allows it, `lym gate timed-host-rule` gives `--host farm`, as the entry's command does. Question 3 (read the tree or commit field of the two baseline records, read only): the board entry names the hub's gate run records in `gate/runs` under the Bolt checkout's `.lym` as the source of the old figures and says "Confirm that each landed commit has the tree its gate ran on, as far as the records show". This supports the read, but the asker's session is told not to read lym's record files in place of a lym verb, so the parent should give that leave in its reply.
- 12-25 10:50 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-25 10:50 settle by ly:RELAY: started an answerer for question #11578 from ly:farm-new-cpu-gate-times:darn, because an answerer reads the run's records before its question reaches the orch
- 12-25 10:36 settle by ly:RELAY: relayed ly:orch's answer to question #11566 to ly:farm-new-cpu-gate-times:darn, because the orch answered the forward of the question
- 12-25 10:35 settle by ly:orch: decision add: Septim gives WSL 16 of its 32 threads, because The orch read .wslconfig on Septim on 2026-12-25: 32 hardware threads, 16 given to WSL. Raising it is the operator's decision and restarts WSL.
- 12-25 10:34 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-25 10:34 settle by ly:RELAY: handed question #11566 on to ly:orch, because the answerer escalated: The question asks to get the farm server on the machine Septim up and to say when `lym gate status` shows it up. That is a step on another machine, which only the operator or someone with a view across runs can take, and the record says to change "no farm setting and nothing on Septim" (decision record, Goal, The report). darn reports that the first warm-up call at 11:31:49 +01:00 was refused with exit 1 (no farm connected to the listener), that no tier ran, that 'lym gate status' at 11:33:44 showed live true and up false, and that it does not fall back to Neve. The cause is to be read on Septim with `lym peer list` (failed or refused release, or a lacking setup script) and `lym farm --probe` (failed start probes). darn also asks whether the refused call counts against the repeats. The record allows "at most 10 calls in all, plus at most 2 repeats for a call that ended with no verdict or ran on another host" (Goal, The runs) and does not say whether a call refused before any tier started counts; darn counts it as no measurement unless told otherwise.
- 12-25 10:34 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-25 10:34 settle by ly:RELAY: filed the user note step-farm-new-cpu-gate-45e14ae7 for farm-new-cpu-gate-times, because a run agent asked for a step only the operator can take, and the board holds it until the run moves on
- 12-25 10:33 settle by ly:RELAY: started an answerer for question #11566 from ly:farm-new-cpu-gate-times:darn, because an answerer reads the run's records before its question reaches the orch
- 12-25 10:31 settle by ly:RELAY: relayed ly:orch's answer to question #11558 to ly:farm-new-cpu-gate-times:darn, because the orch answered the forward of the question
- 12-25 10:31 settle by ly:RELAY: handed question #11558 on to ly:orch, because the answerer escalated: Question 2 needs checkouts of two older commits, which the answerer hands on. The decision record says each call runs "in a checkout of the commit made with `lym fabric add`, never by moving its own branch" (decision-record.md line 21), but states no way to start that checkout at an older commit, nothing about the two branches and their records branches that the asker says would be pushed to origin, and nothing about who removes them. The orch decides whether it makes the two pairs and sends the paths, or lets the asker make them with `git branch gate-bench-a 07eeb1630`, `git branch gate-bench-b 1087ffa43` and `lym fabric add <branch> --adopt-local`, and who removes them afterwards, origin branches included. Question 1 is covered by the record and can be passed on with the answer: yes. Lines 23 to 29 allow `lym gate test --gate finalize --no-carry --host farm` with one warm-up and three measured calls per commit, then one pair started together, at most 10 calls plus at most 2 repeats for a call with no verdict or on another host. `lym gate timed-host-rule` gives `--host farm`; by that rule a call that fails because no farm is connected runs again once one is or is reported to the parent, and never runs on another host.
- 12-25 10:31 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-25 10:31 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-25 10:31 settle by ly:RELAY: batched the held-turn notice #11559 of ly:farm-new-cpu-gate-times:darn, because an answerer works on its question #11558
- 12-25 10:30 settle by ly:RELAY: started an answerer for question #11558 from ly:farm-new-cpu-gate-times:darn, because an answerer reads the run's records before its question reaches the orch
- 12-25 10:28 run-start by ly:DOBBY: started the run's first pass
- 12-25 10:28 board-write by ly:orch: changed T1 farm-new-cpu-gate-times: released, status draft → none, because The operator asked for this check on 2026-12-25
- 12-25 10:28 board-write by ly:orch: created T1 farm-new-cpu-gate-times (task), because The operator asked on 2026-12-25 whether the new CPU in Septim gives faster gates

## F1 farm-new-cpu-ga-cab072-decisions

- 12-25 10:57 board-write by ly:orch: changed F1 farm-new-cpu-ga-cab072-decisions: body, brief, depends_on, because The thread limit is decided; the other two wait for the 32-thread figures

## U2 step-farm-new-cpu-gate-45e14ae7

- 12-25 10:56 board-write by operator: removed U2 step-farm-new-cpu-gate-45e14ae7
- 12-25 10:34 board-write by ly:triage: changed U2 step-farm-new-cpu-gate-45e14ae7: triage_skip, because note step-farm-new-cpu-gate-45e14ae7 is type user; lym board entry-types makes no task of it, and it needs manual operator work

## pattern-code-mismatch

- 12-25 08:01 run-start by ly:DOBBY: started the run's first pass
- 12-25 07:29 board-write by ly:orch: changed T1 pattern-code-mismatch: project none → comment-rewrite, because The operator puts it in P2 (2026-12-25)
- 12-25 07:19 board-write by ly:orch: changed T1 pattern-code-mismatch: released, status draft → none, because The operator approved it on 2026-12-25
- 12-25 07:19 board-write by ly:orch: created T1 pattern-code-mismatch (task), because The operator chose one small task for the 18 places on 2026-12-25; it waits for the rename, as every task made before a rename lands does

## auto-mode-names

- 12-25 07:14 run-start by ly:DOBBY: started the run's first pass
- 12-24 23:42 board-write by ly:orch: changed T3 auto-mode-names: depends_on, because The rename goes last and changes autonomyfold.go too
- 12-24 23:18 board-write by ly:orch: changed T3 auto-mode-names: depends_on, because The rename runs alone last, after every task released before it; the operator put docs-claims-check first.
- 12-24 22:28 board-write by ly:orch: changed T3 auto-mode-names: depends_on, because The operator, 2026-12-24: split the doc round in two, one part per account
- 12-24 22:23 board-write by ly:orch: changed T3 auto-mode-names: body, brief, profile light → solid, title, touches, because The operator wants the names in the code too, not only in the texts, 2026-12-24
- 12-24 22:22 board-write by ly:orch: changed T3 auto-mode-names: released, status draft → none, because The operator settled the names in chat on 2026-12-24
- 12-24 22:22 board-write by ly:orch: created T3 auto-mode-names (task), because The operator settled the names in chat on 2026-12-24

## repo-rewrite-scribe

- 12-25 06:50 landing by ly:DOBBY: repo-rewrite-scribe: landed as e8c755bbd0cd
- 12-25 06:43 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 23:41 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 23:40 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 23:22 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 23:18 run-start by ly:DOBBY: started the run's first pass
- 12-24 23:18 board-write by ly:orch: changed T7 repo-rewrite-scribe: depends_on, because It starts now; its body says how it handles what slack-only-answerable changes.
- 12-24 23:17 board-write by ly:orch: changed T7 repo-rewrite-scribe: body, because The overview and two packages need not wait for slack-only-answerable, so the run can start now and take the two shared packages once that has landed.
- 12-24 23:14 board-write by ly:orch: changed T7 repo-rewrite-scribe: body, because rewrite-docs-2 has landed: the table says so, and the overview section it removed is gone.
- 12-24 23:08 board-write by ly:orch: changed T7 repo-rewrite-scribe: body, because The operator approved on 2026-12-25 running the overview beside the package rounds, since they share no file; rewrite-docs-2 removes the sandbox suites and their overview section.
- 12-24 22:57 board-write by ly:orch: changed T7 repo-rewrite-scribe: body, because rewrite-part-7 has landed, so the table of the rewrite says so.
- 12-24 22:51 board-write by ly:orch: changed T7 repo-rewrite-scribe: body, because rewrite-part-5 has landed, so the table of the rewrite says so.
- 12-24 22:47 board-write by ly:orch: changed T7 repo-rewrite-scribe: body, brief, title, touches, because The operator approved on 2026-12-24 moving the other doc files to rewrite-docs-2; the table also takes the landed parts 2 and 3.
- 12-24 22:29 board-write by ly:orch: changed T7 repo-rewrite-scribe: touches, because The operator, 2026-12-24: split the doc round in two, one part per account
- 12-24 22:28 board-write by ly:orch: changed T7 repo-rewrite-scribe: account, body, brief, depends_on, title, because The operator, 2026-12-24: split the doc round in two, one part per account
- 12-24 22:17 board-write by ly:orch: changed T7 repo-rewrite-scribe: body, because The operator, 2026-12-24: six leads at once in each rewrite part
- 12-24 22:13 board-write by ly:orch: changed T7 repo-rewrite-scribe: body, because The operator, 2026-12-24: T7 cannot run with a stop, since they sleep while it runs; the orch settles what comes up
- 12-24 22:13 board-write by ly:orch: changed T7 repo-rewrite-scribe: body, depends_on, because The operator, 2026-12-24: E4 can be done now, since they sit at the PC; its two packages are left to this task
- 12-24 22:12 board-write by ly:orch: changed T7 repo-rewrite-scribe: released, status draft → none, because The operator, 2026-12-24: T7 waits for every other rewrite part anyway and can be released
- 12-24 22:12 board-write by ly:orch: changed T7 repo-rewrite-scribe: body, run_settings, because The operator, 2026-12-24: T7 waits for every other rewrite part anyway and can be released
- 12-24 22:11 board-write by ly:orch: changed T7 repo-rewrite-scribe: body, because The operator, 2026-12-24: merge the four remaining comment parts into two about equal ones, one per account; parts 1 and 2 have landed

## docs-claims-check

- 12-25 06:49 run-start by ly:DOBBY: started the run's first pass
- 12-24 23:40 board-write by ly:orch: changed T2 docs-claims-check: body, because The rewrite of docs/overview.md reported two claims the code contradicts; the operator asked for these reports to be checked
- 12-24 23:18 board-write by ly:orch: changed T2 docs-claims-check: depends_on, because The operator said on 2026-12-25 that it goes before the rename; it waits for the overview rewrite, whose claims it also takes.
- 12-24 23:12 board-write by ly:orch: changed T2 docs-claims-check: released, status draft → none, because The operator asked on 2026-12-25 for the claims to be checked; it starts by itself after the rename.
- 12-24 23:12 board-write by ly:orch: created T2 docs-claims-check (task), because The operator said on 2026-12-25 that the claims are worth checking once the doc rewrite has landed; it waits for the rename, which changes the same docs.

## rewrite-found-bugs

- 12-24 23:42 run-start by ly:DOBBY: started the run's first pass
- 12-24 23:42 board-write by ly:orch: changed T1 rewrite-found-bugs: released, status draft → none, because Small confirmed fixes, nothing left to decide; overlaps no running task
- 12-24 23:42 board-write by ly:orch: created T1 rewrite-found-bugs (task), because The orch told the operator it would gather the faults the comment rewrite found in one small task; each was confirmed in the code

## T5 rewrite-docs-2

- 12-24 23:31 board-write by operator: removed T5 rewrite-docs-2
- 12-24 23:14 landing by ly:DOBBY: rewrite-docs-2: landed as d87bab4c99e1
- 12-24 23:11 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 23:10 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 23:04 settle by ly:orch: decision add: Remove the manual sandbox suites in this run, because The operator decided on 2026-12-25 to remove the suites here rather than in a task of its own: no trace of a run of them was found since lym is developed on its own repository, while tasks still keep them up to date and a test demands them.
- 12-24 23:00 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 22:51 run-start by ly:DOBBY: started the run's first pass
- 12-24 22:47 board-write by ly:orch: changed T5 rewrite-docs-2: body, brief, title, touches, because The operator approved on 2026-12-24 moving every doc file but docs/overview.md here, since this task starts before repo-rewrite-scribe.
- 12-24 22:28 board-write by ly:orch: changed T5 rewrite-docs-2: released, status draft → none, because The operator, 2026-12-24: split the doc round in two, one part per account
- 12-24 22:28 board-write by ly:orch: created T5 rewrite-docs-2 (task), because The operator, 2026-12-24: split the doc round in two, one part per account

## solid-review-rounds

- 12-24 23:26 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-24 23:26 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-24 23:26 settle by arbiter: circling accept: Code-Bouncer round 1, because F1 ruled: accept the gap. The operator decision of 2026-12-25 in the board entry keeps docs/research as it is, so the outcome of arras-code-perch-yield.md stays as the record of what was decided on 2026-12-10. No BLOCKING finding, no refusal, no fixer work left.
- 12-24 23:18 run-start by ly:DOBBY: started the run's first pass
- 12-24 23:18 board-write by ly:orch: changed T6 solid-review-rounds: depends_on, because It shares no path with the open tasks but the rename, which waits for it.
- 12-24 23:17 board-write by ly:orch: changed T6 solid-review-rounds: released, status draft → none, because The operator ordered it on 2026-12-25.
- 12-24 23:17 board-write by ly:orch: created T6 solid-review-rounds (task), because The operator decided on 2026-12-25 that solid must review more than light; it waits for the rename, as every task made before that lands does.

## rewrite-part-7

- 12-24 22:57 landing by ly:DOBBY: rewrite-part-7: landed as feedfd70ccaa
- 12-24 22:53 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 22:52 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 22:44 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 22:29 run-start by ly:DOBBY: started the run's first pass
- 12-24 22:17 board-write by ly:orch: changed T11 rewrite-part-7: body, because The operator, 2026-12-24: six leads at once in each rewrite part
- 12-24 22:13 board-write by ly:orch: changed T11 rewrite-part-7: body, touches, because The operator, 2026-12-24: E4 can be done now, since they sit at the PC; its two packages leave this part so that both can run at once
- 12-24 22:11 board-write by ly:orch: changed T11 rewrite-part-7: released, status draft → none, because The operator approved the merged parts; depends_on starts each when the part before it on its account has landed
- 12-24 22:10 board-write by ly:orch: changed T7 repo-rewrite-scribe: depends_on; changed T11 rewrite-part-7: body, brief, depends_on, parked, title, touches; merged T12 rewrite-part-8 into rewrite-part-7, because The operator, 2026-12-24: merge the four remaining comment parts into two about equal ones, one per account
- 12-24 21:44 board-write by ly:orch: changed T11 rewrite-part-7: body, because The operator, 2026-12-24: Sonnet as a one-shot rewriter is good enough, so reviewers and checkers go

## rewrite-part-5

- 12-24 22:51 landing by ly:DOBBY: rewrite-part-5: landed as d7143edf0952
- 12-24 22:47 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 22:45 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 22:36 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 22:21 run-start by ly:DOBBY: started the run's first pass
- 12-24 22:17 board-write by ly:orch: changed T9 rewrite-part-5: body, because The operator, 2026-12-24: six leads at once in each rewrite part
- 12-24 22:11 board-write by ly:orch: changed T9 rewrite-part-5: released, status draft → none, because The operator approved the merged parts; depends_on starts each when the part before it on its account has landed
- 12-24 22:10 board-write by ly:orch: changed T7 repo-rewrite-scribe: depends_on; changed T9 rewrite-part-5: account, body, brief, depends_on, parked, title, touches; merged T10 rewrite-part-6 into rewrite-part-5, because The operator, 2026-12-24: merge the four remaining comment parts into two about equal ones, one per account
- 12-24 21:43 board-write by ly:orch: changed T9 rewrite-part-5: body, because The operator, 2026-12-24: Sonnet as a one-shot rewriter is good enough, so reviewers and checkers go

## F1 project-max-runs

- 12-24 22:31 board-write by ly:orch: removed F1 project-max-runs, because The operator approved the removal on 2026-12-24: a project that needs its own limit gets a beam of its own, whose beam.max_runs is that limit.

## rewrite-part-3

- 12-24 22:26 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 22:26 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 22:24 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 22:16 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 22:14 settle by ly:orch: decision add: No reader, reviewer or checker, and no run figures in the change description, because The operator dropped these checks on 2026-12-24, and the orch has the figures by mail

## E2 slack-decision

- 12-24 22:16 board-write by ly:orch: removed E2 slack-decision, because The decision now stands in the run record of slack-only-answerable
- 12-24 22:15 board-write by ly:orch: created E2 slack-decision (note), because The operator agreed to the whole list in chat on 2026-12-24

## slack-only-answerable

- 12-24 22:16 settle by ly:orch: decision add: What goes to Slack at autonomy full, because The operator agreed to the whole list in chat on 2026-12-24
- 12-24 22:16 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 22:15 settle by ly:orch: hold lift, because The operator has settled what goes to Slack and lets the task go on
- 12-24 22:15 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-24 22:14 settle by ly:orch: hold: The operator has not yet settled what goes to Slack, because The operator, 2026-12-24: they are to decide what is sent before this is built
- 12-24 22:14 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-24 22:14 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-24 22:13 run-start by ly:DOBBY: started the run's first pass
- 12-24 22:13 board-write by ly:orch: changed T1 slack-only-answerable: released, status draft → none, because The operator, 2026-12-24: E4 can be done now, since they sit at the PC
- 12-24 22:13 board-write by ly:orch: changed T1 slack-only-answerable: handle E4 → T1, kind note → task, recipe none → darn, status none → draft, because The operator, 2026-12-24: E4 can be done now, since they sit at the PC
- 12-24 22:13 board-write by ly:orch: changed E4 slack-only-answerable: body, parked, profile none → solid, touches, because The operator, 2026-12-24: E4 can be done now, since they sit at the PC

## rewrite-part-4

- 12-24 22:14 settle by ly:RELAY: relayed ly:orch's answer to question #11478 to ly:rewrite-part-4:describe, because the orch answered the forward of the question
- 12-24 22:14 settle by ly:RELAY: handed question #11478 on to ly:orch, because the answerer escalated: I am in doubt, and the records do not explain a gap between the board entry and what the worktree shows. The entry's body, under "You only organise", requires one fresh checker per area that has every changed comment read against the code. The decision record copies that requirement and has no "Added after Discussion" entry that drops it. What the worktree shows at 69f4b92bd: there is no .scratch/rewrite/check/ directory, so none of the check reports the entry asks for exists; .scratch/rewrite/agents.tsv lists no agent of a checker or reader kind; .scratch/rewrite/lead-prompt.md says, "on the operator's word", that no block gets a reviewer and that no agent is started to read, correct or improve what a worker wrote. I found that operator word in neither the board entry nor the decision record. Comments the code contradicts do still stand: of those listed in .scratch/rewrite/contradicted-comments.md, a sample is still in the source, such as `pollFloor` in internal/battenshed/innerrun.go ("floored to it"), internal/fabricengine/referencerule.go ("never recompile") and internal/shedverbs/testsupport_test.go (`assertNoFailedWrite`). I did not check every entry of that list. The orch should say whether the per-area check was dropped by the operator or is still owed. If it was dropped, or stays undone, the description should tell the reader that the changed comments were not checked against the code and that known contradicted comments remain; if it is still owed, it has to run before the description claims it.
- 12-24 22:14 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-24 22:13 settle by ly:RELAY: started an answerer for question #11478 from ly:rewrite-part-4:describe, because an answerer reads the run's records before its question reaches the orch
- 12-24 22:12 settle by ly:RELAY: relayed ly:orch's answer to question #11474 to ly:rewrite-part-4:describe, because the orch answered the forward of the question
- 12-24 22:11 settle by ly:RELAY: handed question #11474 on to ly:orch, because the answerer escalated: The records do not answer this: it needs a view outside them (the figures as mailed to the orch), and I am in doubt about leaving them out. The board entry and the decision record ('## What to report') say to mail the orch the figures and 'Put the same in the change description.', so omitting them would depart from the entry. Neither holds any figure, and I found no file under the worktree's .scratch with the final per-round totals. The describe step asks the orch to send the final figures per round (areas and blocks, wall time, failed checks, comments read, new false claims and lost warnings per 100 comments, limit errors, cost at list price by role), or to name a file that holds them and allow it to be read. Partial sources seen in /home/knatte/Code/loomyard-LYMHUB/rewrite-part-4/.scratch/rewrite, not checked for completeness: the per-area reports short-area-NN.md and long-area-NN.md, agents.tsv (one cost line per agent, written by cost.sh) and contradicted-comments.md.
- 12-24 22:11 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-24 22:11 settle by ly:RELAY: started an answerer for question #11474 from ly:rewrite-part-4:describe, because an answerer reads the run's records before its question reaches the orch
- 12-24 22:10 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 22:10 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 22:06 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 21:58 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 21:42 settle by ly:orch: hold lift, because Part 1's coordinator has ended its work, so account B is free for the next rewrite part

## rewrite-part-2

- 12-24 22:04 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind

## pilot-comment-contradictions

- 12-24 21:49 settle by ly:RELAY: relayed ly:orch's answer to question #11449 to ly:pilot-comment-contradictions:darn, because the orch answered the forward of the question
- 12-24 21:48 settle by ly:orch: decision add: No test seam: the task corrects comments only, because The board entry has the run correct false comments and change no code, so there is no behaviour to test
- 12-24 21:48 settle by ly:RELAY: handed question #11449 on to ly:orch, because the answerer escalated: A 'No test seam' entry needs a reason confirmed in the run's diff, and there is no diff yet, so I am in doubt: in worktree pilot-comment-contradictions, HEAD equals the merge base with main (d7f5aa4d5) and git status is clean. The asker is still checking the listed comments. The board entry's Goal does point to a comment-only change: 'Check each against the code as it stands now, and correct those that are false' and 'Where the comment says what the code should do and the code is wrong, report the code as a bug and change neither.' The orch can record the decision on that basis, or have darn ask again once its comment edits are in the worktree.
- 12-24 21:48 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-24 21:48 settle by ly:RELAY: started an answerer for question #11449 from ly:pilot-comment-contradictions:darn, because an answerer reads the run's records before its question reaches the orch
- 12-24 21:46 run-start by ly:DOBBY: started the run's first pass

## draft-after-start

- 12-24 21:49 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-24 21:49 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-24 21:49 settle by arbiter: circling continue: Code-Bouncer round 1, because F5 is already asked for by the board entry: "In no case does the call answer ok while the run goes on", and a start that has not yet made its worktree may give way to the draft. The second claim at Worktree-Create runs before the worktree exists, so build the second choice of F5: the owner write with a Claim leaves a draft task unwritten and reports it, claimBoardEntry refuses the row naming the release as way forward, and the halted transition at Worktree-Create leaves that draft standing. A draft beam project is still claimed as before.

## rewrite-check-layout

- 12-24 21:46 run-start by ly:DOBBY: started the run's first pass

## T12 rewrite-part-8

- 12-24 21:44 board-write by ly:orch: changed T12 rewrite-part-8: body, because The operator, 2026-12-24: Sonnet as a one-shot rewriter is good enough, so reviewers and checkers go

## T10 rewrite-part-6

- 12-24 21:43 board-write by ly:orch: changed T10 rewrite-part-6: body, because The operator, 2026-12-24: Sonnet as a one-shot rewriter is good enough, so reviewers and checkers go

## rewrite-part-1

- 12-24 21:43 settle by ly:RELAY: dropped the orch's reply to the forward of question #11432, because the original is settled, moved to the orch or gone
- 12-24 21:42 settle by ly:RELAY: handed question #11432 on to ly:orch, because the answerer escalated: I hand both questions on, because I am in doubt on each and one verdict covers both. Question 1: neither the board entry nor the decision record says anything about the gate host or about running a call with --host local while the hub's gate_host is farm, so allowing it would grant what they do not state. The `lym gate timed-host-rule` text covers timed calls that are compared, which this call is not. Line 30 of the decision record ("the work itself has no time limit, and no check is skipped to save time") means the 3 tier1 guard tests still have to run, but does not say on which host. Whether septim is back, or the run may go local, needs a view beyond this run's records. Question 2: the record does ask for the report in the change description (line 49, "Put the same in the change description", under "What to report"), but it does not say that the report is entered as a decision in the record, and the report is not a decision that follows from it. Whether to run `lym loom decision add --by parent` with /home/knatte/Code/loomyard-LYMHUB/rewrite-part-1/.scratch/rewrite/mail-closing.md is for the orch.
- 12-24 21:42 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-24 21:42 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-24 21:42 settle by ly:RELAY: started an answerer for question #11432 from ly:rewrite-part-1:sampler, because an answerer reads the run's records before its question reaches the orch

## Events with no entry

- 12-25 20:47 board-write by operator: changed T4 farm-gate-unrestored-local: depends_on; changed T7 dotnet-all-targets-one-project: depends_on; removed T6 dotnet-gate-several-projects
- 12-25 20:31 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-25 20:29 settle by ly:triage: the triage agent settled its line: tasks made: `dotnet-all-targets-one-project` (`dotnet-all-targets-one-project`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: none, because Made the lone bug note a draft darn task with profile solid, since splitting the whole run changes the green record; it stays a draft with no depends_on because it is in the open project csharp-runs, so set its wait on dotnet-gate-several-projects when the draft offer releases it.
- 12-25 20:29 settle by ly:AUTONOMY: started the triage agent ly:triage over dotnet-all-targets-one-project, because the note-to-task row gives the module the line's notes
- 12-25 20:24 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-25 20:24 board-write by operator: changed T3 run-fault-trial: depends_on; changed T6 dotnet-gate-several-projects: depends_on; changed F5 csharp-farm-trial-decisions: depends_on; removed T10 weave-batch-gate-parent-merge; removed T7 csharp-farm-trial
- 12-25 20:22 settle by ly:triage: the triage agent settled its line: tasks made: `land-pull-in-flight-landing` (`land-pull-in-flight-landing`), `tackler-empty-trace-markers` (`tackler-empty-trace-markers`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: none, because Made B1 a darn task of profile solid and B4 one of profile light, not bundled since their packages differ; both stay drafts with no depends_on set, because the triage rules leave a task in project unattended-nights to the draft offer.
- 12-25 20:21 settle by ly:AUTONOMY: started the triage agent ly:triage over land-pull-in-flight-landing, tackler-empty-trace-markers, because the note-to-task row gives the module the line's notes
- 12-25 20:21 settle by ly:triage: the triage agent settled its line: tasks made: `batch-gate-lock-file-halt` (`batch-gate-lock-file-halt`), `farm-gate-unrestored-local` (`farm-gate-unrestored-local`, `dotnet-workload-check-local-gate`, `farm-build-errors-last-only`), `farm-nuget-audit-offline` (`farm-nuget-audit-offline`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: none, because Made three draft darn tasks: batch-gate-lock-file-halt (light), a solid bundle in farm-gate-unrestored-local of the three notes sharing internal/gatecli, and farm-nuget-audit-offline (light). None is released and no depends_on is set, since all stay in the open project csharp-runs, which the triage rules leave to the draft offer. Waits to set at release: batch-gate-lock-file-halt on dotnet-gate-several-projects and csharp-farm-trial; farm-gate-unrestored-local on weave-batch-gate-parent-merge, dotnet-gate-several-projects, csharp-farm-trial, several-languages-research and batch-gate-lock-file-halt; farm-nuget-audit-offline on dotnet-gate-several-projects, csharp-farm-trial, several-languages-research, batch-gate-lock-file-halt and farm-gate-unrestored-local. The bundle's brief covers only its first note, since the create write refuses a brief.
- 12-25 20:21 board-write by operator: changed F4 hub-several-languages: depends_on; removed T2 auto-button-inherit; removed T9 several-languages-research
- 12-25 20:20 settle by ly:AUTONOMY: started the triage agent ly:triage over batch-gate-lock-file-halt, farm-gate-unrestored-local, dotnet-workload-check-local-gate, farm-nuget-audit-offline, farm-build-errors-last-only, because the note-to-task row gives the module the line's notes
- 12-25 20:03 settle by ly:triage: the triage agent settled its line: tasks made: `farm-cpu-baseline-noise` (`farm-cpu-baseline-noise`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: none, because Made the bug note farm-cpu-baseline-noise a draft darn task, profile solid since it changes which cost rises the gate records and reports (T8, touches internal/gatecli, internal/testcost, internal/gateslot). It is left a draft with no depends_on set, since its project unattended-nights is not done, a beam or the bundled-fixes project; at release it waits on weave-batch-gate-parent-merge, report-subdirectory-anchor and dotnet-gate-several-projects.
- 12-25 20:02 settle by ly:AUTONOMY: started the triage agent ly:triage over farm-cpu-baseline-noise, because the note-to-task row gives the module the line's notes
- 12-25 19:28 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-25 19:28 board-write by operator: changed T3 run-fault-trial: depends_on; changed T10 weave-batch-gate-parent-merge: depends_on; removed T9 farm-refusal-hides-guard-step
- 12-25 19:26 board-write by operator: changed T3 run-fault-trial: depends_on; removed T1 intake-start-cut-off
- 12-25 18:59 board-write by operator: changed F2 csharp-run-trial-decisions: depends_on; removed T6 csharp-run-trial; removed T8 stencil-mail-lists-all-names
- 12-25 18:52 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-25 18:52 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-25 18:51 board-write by operator: changed F1 project-goal: depends_on; changed F3 goal-driven-research-decisions: depends_on; removed T7 goal-driven-research
- 12-25 18:48 board-write by operator: changed T9 farm-refusal-hides-guard-step: depends_on; removed T4 wsl-lan-announce
- 12-25 18:39 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-25 18:38 board-write by operator: changed T8 stencil-mail-lists-all-names: depends_on; removed T2 edit-trailing-space
- 12-25 18:36 board-write by operator: changed T3 run-fault-trial: depends_on; changed T8 stencil-mail-lists-all-names: depends_on; removed T7 burler-fix-halt-no-cause
- 12-25 18:31 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-25 18:25 settle by ly:triage: the triage agent settled its line: tasks made: `edit-trailing-space` (`edit-trailing-space`), `burler-fix-halt-no-cause` (`burler-fix-halt-no-cause`), `farm-refusal-hides-guard-step` (`farm-refusal-hides-guard-step`, `sleep-seconds-noise-fails-gate`, `card-gate-skips-file-length`, `farm-build-mismatch-fails-gate`, `cold-fixer-edits-unreported`, `farm-compiler-panic-fails-gate`), `stencil-mail-lists-all-names` (`stencil-mail-lists-all-names`), `weave-batch-gate-parent-merge` (`weave-batch-gate-parent-merge`, `weave-verify-stop-no-cause`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `edit-trailing-space`, `burler-fix-halt-no-cause`, `farm-refusal-hides-guard-step`, `stencil-mail-lists-all-names`, `weave-batch-gate-parent-merge`, because Made and released five darn tasks from the eleven notes: three lone notes as light tasks, and two solid bundles by shared packages (six gate notes, two weaver notes); the gate bundle waits on wsl-lan-announce and the weaver bundle on the gate bundle, with the reverse waits dropped to avoid a cycle. The gate bundle keeps the brief of its kept note, which covers only one of its six faults, since a create write may not change a brief.
- 12-25 18:23 settle by ly:AUTONOMY: started the triage agent ly:triage over edit-trailing-space, burler-fix-halt-no-cause, farm-refusal-hides-guard-step, sleep-seconds-noise-fails-gate, stencil-mail-lists-all-names, weave-batch-gate-parent-merge, weave-verify-stop-no-cause, card-gate-skips-file-length, farm-build-mismatch-fails-gate, cold-fixer-edits-unreported, farm-compiler-panic-fails-gate, because the note-to-task row gives the module the line's notes
- 12-25 18:23 settle by ly:AUTONOMY: mailed ly:orch the intake item with its orch instruction, because the orch verdict of the item's row
- 12-25 18:23 settle by ly:triage: the triage agent settled its line: tasks made: `intake-start-cut-off` (`intake-start-cut-off`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: none, because Made intake-start-cut-off (B1, now T1) a draft darn task with profile solid, since the fault may lie in the shared agent start. It is left a draft with no depends_on set, because it stays in project unattended-nights, so the draft offer releases it with its project.
- 12-25 18:22 settle by ly:AUTONOMY: started the triage agent ly:triage over intake-start-cut-off, because the note-to-task row gives the module the line's notes
- 12-25 18:22 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `septim-gaming-mode-setup`; notes waiting: none; notes gone: none; tasks released: none, because U4 septim-gaming-mode-setup is a user note, which is never a task, and its deploy and steps are the operator's manual work, so I set a triage_skip on it and made no task.
- 12-25 18:22 settle by ly:AUTONOMY: started the triage agent ly:triage over septim-gaming-mode-setup, because the note-to-task row gives the module the line's notes
- 12-25 18:02 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-25 17:52 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `laptop-join-through-neve`; notes waiting: none; notes gone: none; tasks released: none, because laptop-join-through-neve (U3) is a user note, which is never a task and needs the operator at a terminal, so I set its triage_skip and made no task.
- 12-25 17:52 settle by ly:AUTONOMY: started the triage agent ly:triage over laptop-join-through-neve, because the note-to-task row gives the module the line's notes
- 12-25 17:52 board-write by ly:orch: changed T2 farm-gaming-mode: depends_on; removed T1 farm-explicit-start
- 12-25 17:51 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `hub-view-walkthrough`; notes waiting: none; notes gone: none; tasks released: none, because The only listed note, hub-view-walkthrough (U2), is typed user, which the entry types never make a task, so I set a triage_skip on it and made no task.
- 12-25 17:51 settle by ly:AUTONOMY: started the triage agent ly:triage over hub-view-walkthrough, because the note-to-task row gives the module the line's notes
- 12-25 17:45 settle by ly:RELAY: dropped ly:farm-gaming-mode:darn's reply #11652, because its forward has no entry in the relay record
- 12-25 17:37 settle by ly:RELAY: dropped ly:farm-gaming-mode:darn's reply #11643, because its forward has no entry in the relay record
- 12-25 17:32 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-25 17:31 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-25 17:31 board-write by operator: removed U2 step-farm-explicit-star-2dd49603; removed U3 septim-farm-on-for-t1
- 12-25 17:31 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-25 17:08 settle by ly:RELAY: dropped ly:farm-explicit-start:darn's reply #11629, because its forward has no entry in the relay record
- 12-25 16:44 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `septim-farm-on-for-t1`; notes waiting: none; notes gone: none; tasks released: none, because U3 is a user-type note, which is never a task, and it is a step only the operator can take on Septim, so I set a triage_skip on it and made no task.
- 12-25 16:43 settle by ly:AUTONOMY: started the triage agent ly:triage over septim-farm-on-for-t1, because the note-to-task row gives the module the line's notes
- 12-25 16:43 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `step-farm-explicit-star-2dd49603`; notes waiting: none; notes gone: none; tasks released: none, because The only listed note has type user, which never becomes a task, and it records a manual operator step for run farm-explicit-start, so I set a triage_skip on it and made no task.
- 12-25 16:43 settle by ly:AUTONOMY: started the triage agent ly:triage over step-farm-explicit-star-2dd49603, because the note-to-task row gives the module the line's notes
- 12-25 16:33 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-25 16:31 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-25 16:04 board-write by operator: removed T2 farm-pair-watch-limit-decisions; removed U2 septim-start-farm
- 12-25 15:33 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `septim-start-farm`; notes waiting: none; notes gone: none; tasks released: none, because U2 septim-start-farm is a user note, which `lym board entry-types` never makes a task, and only someone at Septim can do it, so I set a triage_skip on it and made no task.
- 12-25 15:33 settle by ly:AUTONOMY: started the triage agent ly:triage over septim-start-farm, because the note-to-task row gives the module the line's notes
- 12-25 11:44 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-25 11:40 settle by ly:RELAY: dropped ly:farm-pair-watch-limit-decisions:darn's reply #11611, because its forward has no entry in the relay record
- 12-25 11:39 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-25 11:26 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-25 11:26 board-write by operator: changed F1 farm-pair-watch-limit-decisions: depends_on; removed T2 farm-32-threads-gate-times; removed T3 farm-pair-watch-limit
- 12-25 11:15 settle by ly:triage: the triage agent settled its line: tasks made: `hubview-port-test-flake` (`hubview-port-test-flake`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: none, because B1 is a lone bug note, so it became the draft darn task hubview-port-test-flake (T1), profile light, touches internal/hubview. It stays a draft with no depends_on set, because it stays in the project unattended-nights, which is not a done project, a beam or the bundled-fixes project, so the draft offer releases it with its project.
- 12-25 11:14 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-25 11:14 settle by ly:AUTONOMY: started the triage agent ly:triage over hubview-port-test-flake, because the note-to-task row gives the module the line's notes
- 12-25 11:14 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-25 10:58 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-25 10:56 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-25 10:44 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-25 10:35 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `step-farm-new-cpu-gate-45e14ae7`; notes waiting: none; notes gone: none; tasks released: none, because The one listed note is type user, which is never a task, and its step on Septim only the operator can take, so I set a triage_skip on it and made no task.
- 12-25 10:34 settle by ly:AUTONOMY: started the triage agent ly:triage over step-farm-new-cpu-gate-45e14ae7, because the note-to-task row gives the module the line's notes
- 12-25 10:31 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-25 10:31 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-25 10:28 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-25 08:23 board-write by operator: removed T3 auto-mode-names; removed T1 pattern-code-mismatch
- 12-25 08:02 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-25 07:14 board-write by operator: changed T3 auto-mode-names: depends_on; removed T2 docs-claims-check
- 12-25 07:02 board-write by operator: changed T3 auto-mode-names: depends_on; removed T1 rewrite-found-bugs
- 12-25 06:50 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-25 06:50 board-write by operator: changed T3 auto-mode-names: depends_on; changed T2 docs-claims-check: depends_on; removed T7 repo-rewrite-scribe
- 12-25 06:42 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-25 06:42 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-24 23:34 board-write by operator: changed T3 auto-mode-names: depends_on; removed T1 slack-only-answerable; removed T6 solid-review-rounds
- 12-24 23:33 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-24 23:14 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-24 22:57 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-24 22:57 board-write by operator: changed T4 wsl-lan-announce: depends_on; changed T7 repo-rewrite-scribe: depends_on; removed T11 rewrite-part-7
- 12-24 22:51 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-24 22:51 board-write by operator: changed T11 rewrite-part-7: depends_on; changed T5 rewrite-docs-2: depends_on; removed T2 rewrite-part-3; removed T9 rewrite-part-5
- 12-24 22:40 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-24 22:23 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-24 22:21 board-write by operator: changed T7 repo-rewrite-scribe: depends_on; changed T9 rewrite-part-5: depends_on; removed T3 rewrite-part-4
- 12-24 22:18 board-write by operator: changed T7 repo-rewrite-scribe: depends_on; removed T5 rewrite-check-layout; removed T13 draft-after-start
- 12-24 22:13 settle by ly:triage: the triage agent settled its line: tasks made: `slack-only-answerable` (`slack-only-answerable`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `slack-only-answerable`, because slack-only-answerable (listed as E4) is no longer a note: it is already the released darn task T1, profile solid, so I made no write on it.
- 12-24 22:13 settle by ly:AUTONOMY: started the triage agent ly:triage over slack-only-answerable, because the note-to-task row gives the module the line's notes
- 12-24 22:10 board-write by operator: changed T4 wsl-lan-announce: depends_on; changed T5 rewrite-check-layout: depends_on; changed T7 repo-rewrite-scribe: depends_on; removed T6 pilot-comment-contradictions; removed T8 rewrite-part-1; removed T1 rewrite-part-2
- 12-24 21:47 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-24 21:41 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-24 21:40 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-24 21:40 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind

