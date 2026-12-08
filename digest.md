# Hub digest

The important events of the 24 hours up to 2026-12-08T13:32:46Z UTC, newest first, grouped by entry.
It is rendered from `_lym/events/hub-events.jsonl` on every change of the record and is overwritten.

## git-repo-compact-followup-6c90cf

- 12-08 13:32 run-start by ly:DOBBY: started the run's first pass
- 12-08 13:32 board-write by ly:orch: changed T1 git-repo-compact-followup-6c90cf: released, status draft → none, because operator go-ahead 2026-12-08
- 12-08 13:32 board-write by ly:orch: changed T1 git-repo-compact-followup-6c90cf: profile none → light, because reports read origin archive tags on demand
- 12-08 13:32 board-write by ly:orch: changed T1 git-repo-compact-followup-6c90cf: handle E2 → T1, kind note → task, status none → draft, because operator go-ahead 2026-12-08: reports fetch older runs from origin
- 12-08 13:09 board-write by operator: created E2 git-repo-compact-followup-6c90cf (note)

## finalize-gate-sc-followup-6043ca

- 12-08 13:32 landing by ly:DOBBY: finalize-gate-sc-followup-6043ca: landed as c62de2c622b9
- 12-08 12:47 run-start by ly:DOBBY: started the run's first pass
- 12-08 12:47 board-write by ly:orch: changed T1 finalize-gate-sc-followup-6043ca: released, status draft → none, because operator go-ahead 2026-12-08
- 12-08 12:47 board-write by ly:orch: changed T1 finalize-gate-sc-followup-6043ca: profile none → light, because small gate change
- 12-08 12:47 board-write by ly:orch: changed T1 finalize-gate-sc-followup-6043ca: handle E2 → T1, kind note → task, status none → draft, because operator approved E2 (2026-12-08)
- 12-08 11:57 board-write by operator: created E2 finalize-gate-sc-followup-6043ca (note)

## E3 git-repo-compact-followup-06e775

- 12-08 13:31 board-write by ly:orch: removed E3 git-repo-compact-followup-06e775, because operator wants no after-measurement notes; the orch measures the stores itself
- 12-08 13:27 board-write by ly:triage: changed E3 git-repo-compact-followup-06e775: triage_skip, because E3 git-repo-compact-followup-06e775: skip rule, the work waits on an event outside the agents (the installed build's first compaction) and is a measurement, not code.
- 12-08 13:09 board-write by operator: created E3 git-repo-compact-followup-06e775 (note)

## git-repo-compaction

- 12-08 13:26 landing by ly:DOBBY: git-repo-compaction: landed as cb8c93186f2c
- 12-08 13:26 board-write by operator: removed T2 git-repo-compaction
- 12-08 13:18 settle by ly:AUTONOMY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's row
- 12-08 13:18 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-08 13:18 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-2
- 12-08 13:18 settle by arbiter: circling accept: Code-Bouncer round 2, because Round 2 decision escalation, scope closed. F13 and F14 are settled by the record's rulings arbiter-r1-8dbf22 (date an archive tag by the committer time of the commit it names) and arbiter-r1-06e775 (after figures recorded after the installed build's first daily compaction); neither leaves fixer work. F11, the only BLOCKING finding, is closed by the verifier: 128da9b93 moves the compaction kind and recorded times into fabriccore.StoreCompactionFor/RecordedTimes with a tier0 table. F12 (LOW) is answered by 0a50fa084/0999669f5 in reportengine/doc.go. No open BLOCKING, live gate not red.
- 12-08 13:09 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-08 13:09 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-08 13:09 settle by arbiter: circling continue: Code-Bouncer round 1, because Arbiter rulings: F2 accept that run reports cover only the local archive-tag retention window, and the fixer states so in internal/reportengine/doc.go's run-unit section and in PATTERN-pair-remote's 'lym report landed' sentence (in scope); F3 accept dating a tag by the committer time of the commit it names, which matches how reportengine already dates a run and is documented in fabriccore/housekeeping.go, template.yaml and PATTERN-fabric-boundary.md (no fixer work); F4 accept the gap: the board entry places the first compaction after landing, so the after figures are recorded after landing as a follow-up note (no fixer work). F1, F5 and F6 were fixed by round 1's fixer and are re-reviewed in round 2; F1 stays an open BLOCKING ledger entry, so an accept is held.
- 12-08 12:55 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-08 12:47 run-start by ly:DOBBY: started the run's first pass
- 12-08 12:47 board-write by ly:orch: changed T2 git-repo-compaction: released, status draft → none, because operator go-ahead 2026-12-08
- 12-08 12:47 board-write by ly:orch: created T2 git-repo-compaction (task), because operator chose 30-day archive tag retention, 2026-12-08

## kwin-anchor-prime-window

- 12-08 13:06 landing by ly:DOBBY: kwin-anchor-prime-window: landed as 64fe5dde43c1
- 12-08 13:06 board-write by operator: removed T5 kwin-anchor-prime-window
- 12-08 12:33 run-start by ly:DOBBY: started the run's first pass
- 12-08 12:15 board-write by ly:orch: changed T5 kwin-anchor-prime-window: body, title
- 12-08 12:13 board-write by ly:orch: changed T5 kwin-anchor-prime-window: body, title
- 12-08 12:09 board-write by ly:orch: changed T5 kwin-anchor-prime-window: released, status draft → none
- 12-08 12:09 board-write by ly:orch: created T5 kwin-anchor-prime-window (task)

## hardener-any-repo

- 12-08 13:06 run-start by ly:DOBBY: started the run's first pass
- 12-08 12:56 board-write by ly:orch: changed T3 hardener-any-repo: released, status draft → none, because operator go-ahead 2026-12-08
- 12-08 12:56 board-write by ly:orch: changed T3 hardener-any-repo: profile none → solid, because hardener stencils and campaign substrate, operator approved darn solid
- 12-08 12:56 board-write by ly:orch: changed T3 hardener-any-repo: handle E2 → T3, kind note → task, status none → draft, because operator go-ahead 2026-12-08
- 12-08 12:56 board-write by ly:orch: created E2 hardener-any-repo (note), because operator: the hardener is meant to harden any repository (2026-12-08)

## R3 compaction-after-figures

- 12-08 12:55 board-write by ly:orch: removed R3 compaction-after-figures, because operator wants no after-measurement notes; the orch measures after landing
- 12-08 12:55 board-write by ly:triage: changed R3 compaction-after-figures: triage_skip, because R3 compaction-after-figures: skip rule, its work waits on git-repo-compaction (still open) and a later daily compaction.

## E3 lym-calls-tenter-followup-083fbf

- 12-08 12:40 board-write by ly:orch: removed E3 lym-calls-tenter-followup-083fbf
- 12-08 12:27 board-write by ly:triage: changed E3 lym-calls-tenter-followup-083fbf: triage_skip, because Triage line E2/E3/E4: E3 waits on work outside this hub's agents (a new tenter version), so the skip rule applies.
- 12-08 12:19 board-write by operator: created E3 lym-calls-tenter-followup-083fbf (note)

## E1 area-network-policy

- 12-08 12:40 board-write by ly:orch: changed E1 area-network-policy: body
- 12-08 11:28 board-write by ly:orch: changed E1 area-network-policy: body
- 12-08 11:20 board-write by ly:orch: changed E1 area-network-policy: project none → closed-area
- 12-08 09:38 board-write by ly:orch: changed E1 area-network-policy: depends_on
- 12-08 09:32 board-write by ly:triage: changed E1 area-network-policy: triage_skip, because E1 area-network-policy: skip rule, its work waits on tenter outside this hub agents
- 12-08 09:30 board-write by ly:orch: changed E1 area-network-policy: body, brief, title
- 12-08 09:30 board-write by ly:orch: renamed research-strand-no-source to area-network-policy

## P7 closed-area

- 12-08 12:39 board-write by ly:orch: changed P7 closed-area: body
- 12-08 11:09 board-write by ly:orch: changed P7 closed-area: body, title
- 12-08 09:38 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-08 09:37 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row

## E4 dobby-cpu-cost-followup-4195df

- 12-08 12:39 board-write by ly:orch: removed E4 dobby-cpu-cost-followup-4195df
- 12-08 12:27 board-write by operator: created E4 dobby-cpu-cost-followup-4195df (note)

## dobby-cpu-cost

- 12-08 12:36 landing by ly:DOBBY: dobby-cpu-cost: landed as a3659d1f5477
- 12-08 12:27 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-08 12:27 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-2
- 12-08 12:27 settle by arbiter: circling accept: Code-Bouncer round 2, because Arbiter ruling on F11 (carries F2): the shared go-git object store stands as this task's answer, as parent ruling parent-98a71c already settles; no fixer work is left, the round holds no BLOCKING finding and its gate is green (gitrepo tier 1: 382 passed), and the Bouncer judged it CONVERGED.
- 12-08 12:21 settle by ly:orch: resume
- 12-08 12:21 settle by ly:orch: circling continue: Code-Bouncer round 1
- 12-08 12:21 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-08 12:21 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-08 12:21 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-08 12:21 settle by ly:AUTONOMY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's row
- 12-08 12:21 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-08 12:00 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-08 11:51 run-start by ly:DOBBY: started the run's first pass
- 12-08 11:43 board-write by ly:orch: changed T3 dobby-cpu-cost: released, status draft → none
- 12-08 11:43 board-write by ly:orch: changed T3 dobby-cpu-cost: profile none → solid
- 12-08 11:43 board-write by ly:orch: changed T3 dobby-cpu-cost: handle E3 → T3, kind note → task, status none → draft
- 12-08 11:27 board-write by ly:orch: changed E3 dobby-cpu-cost: body, title
- 12-08 11:26 board-write by ly:orch: created E3 dobby-cpu-cost (note)

## statusline-account-name

- 12-08 12:34 landing by ly:DOBBY: statusline-account-name: landed as 265613a36a79
- 12-08 12:26 run-start by ly:DOBBY: started the run's first pass
- 12-08 11:59 board-write by ly:orch: changed T4 statusline-account-name: released, status draft → none
- 12-08 11:59 board-write by ly:orch: created T4 statusline-account-name (task)

## lym-calls-tenter

- 12-08 12:34 landing by ly:DOBBY: lym-calls-tenter: landed as 29eac013cdc7
- 12-08 12:19 settle by ly:AUTONOMY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's row
- 12-08 12:19 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-08 12:19 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-08 12:18 settle by arbiter: circling continue: Code-Bouncer round 1, because Arbiter ruling F2: keep the creel directory's write rule (option a). The record pins tenter v0.1.0, which has no access name narrower than write, and makes any tenter upgrade a task of its own; the fixer states in the change description that the area may make any file, directory, symbolic link or fifo in its creel directory, not 'a little wider'. F1's BLOCKING fix (fe9c435b6) already follows option a; the next round re-reviews it.
- 12-08 11:30 run-start by ly:DOBBY: started the run's first pass
- 12-08 11:30 board-write by ly:orch: changed T2 lym-calls-tenter: released, status draft → none
- 12-08 11:30 board-write by ly:orch: changed T2 lym-calls-tenter: profile none → solid, triage_skip
- 12-08 11:30 board-write by ly:orch: changed T2 lym-calls-tenter: handle E2 → T2, kind note → task, status none → draft
- 12-08 11:30 board-write by ly:orch: changed E2 lym-calls-tenter: body
- 12-08 11:28 board-write by ly:orch: changed E2 lym-calls-tenter: body
- 12-08 11:27 board-write by ly:triage: changed E2 lym-calls-tenter: triage_skip, because E2 waits on tenter version tag outside this machine's agents (rule: skip a note waiting on something outside).
- 12-08 11:02 board-write by ly:orch: changed E2 lym-calls-tenter: body
- 12-08 10:35 board-write by ly:orch: changed E2 lym-calls-tenter: body
- 12-08 10:28 board-write by ly:orch: changed E2 lym-calls-tenter: body; merged E3 area-to-tenter-followup-373cde into lym-calls-tenter
- 12-08 09:37 board-write by ly:orch: changed E2 lym-calls-tenter: depends_on
- 12-08 09:37 board-write by ly:orch: created E2 lym-calls-tenter (note)

## dotnet-workload-notify-off

- 12-08 12:34 landing by ly:DOBBY: dotnet-workload-notify-off: landed as 407ceda71d47
- 12-08 12:21 run-start by ly:DOBBY: started the run's first pass
- 12-08 11:56 board-write by ly:orch: changed T1 dotnet-workload-notify-off: profile light → docs
- 12-08 11:54 board-write by ly:orch: changed T1 dotnet-workload-notify-off: released, status draft → none
- 12-08 11:54 board-write by ly:orch: created T1 dotnet-workload-notify-off (task)

## finalize-gate-scales-with-change

- 12-08 12:22 landing by ly:DOBBY: finalize-gate-scales-with-change: landed as fea0f1f83efe
- 12-08 12:22 board-write by operator: removed T8 finalize-gate-scales-with-change
- 12-08 12:07 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-08 12:07 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-2
- 12-08 12:06 settle by arbiter: circling accept: Code-Bouncer round 2, because Round 2, cause decision, no refusal. F1 and F3 (BLOCKING) are fixed in a4eb94704 and 3f51c73bb, the verifier closed both, and every ledger entry is resolved with a green live gate. Ruling on F2: accept the gap, as ruling arbiter-r1-6043ca already does (option a), with the follow-up board note finalize-gate-sc-followup-6043ca; no fixer work is left.
- 12-08 11:57 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-08 11:57 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-08 11:57 settle by arbiter: circling continue: Code-Bouncer round 1, because Arbiter rulings: F2 in scope as option (a), the entry's Expected asks that a shared-type change run every landing tier whole; a dotnet diff_only or low-risk narrowing whose derived share selects classes in more than one test project keeps that directory's tiers whole with a fallback line, while python and typescript import closures need no extra cut. F6 gap accepted: a filtered vstest run that discovers no test passes, so the cost is only the build; per-tier filter preselection filed as follow-up. F1 and F3 are fixed in bb22eedf0/2f20bd925 and need the next round's review to close.
- 12-08 11:29 run-start by ly:DOBBY: started the run's first pass
- 12-08 09:33 board-write by ly:orch: changed T8 finalize-gate-scales-with-change: released, status draft → none
- 12-08 09:33 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-08 09:32 board-write by ly:orch: changed T8 finalize-gate-scales-with-change: depends_on
- 12-08 09:32 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-08 09:32 board-write by ly:orch: changed T8 finalize-gate-scales-with-change: profile none → solid
- 12-08 09:32 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-08 09:32 board-write by ly:orch: changed T8 finalize-gate-scales-with-change: handle E5 → T8, kind note → task, status none → draft

## R3 dobby-cpu-after-shared-store

- 12-08 12:05 board-write by ly:orch: removed R3 dobby-cpu-after-shared-store

## dotnet-clr-crash-cause

- 12-08 11:51 landing by ly:DOBBY: dotnet-clr-crash-cause: landed as f7f1b63788ff
- 12-08 11:51 board-write by operator: removed T1 dotnet-clr-crash-cause
- 12-08 11:33 settle by ly:AUTONOMY: relayed ly:orch's answer to question #6861 to ly:dotnet-clr-crash-cause:darn, because the orch answered the forward of the question
- 12-08 11:32 settle by ly:orch: decision add: No bug fixed: a study that commits only its report, because The entry says a study, no fix; the scratchpad is the session's own temp space, outside the repository and the hub.
- 12-08 11:32 settle by ly:AUTONOMY: handed question #6861 on to ly:orch, because the answerer escalated: Two of the three questions fall outside what the run's records answer. (1) asks for a decision to be recorded with `lym loom decision add`; an answerer never records a decision, and the decision record's Decisions section is empty, so the orch must record it or tell the writer to. The entry's Task line "A study, no fix: find what makes `dotnet` crash, and commit a report." backs the substance. (3) asks where the direct `dotnet build` runs may happen: the entry's third Task bullet caps them ("at most five direct `dotnet build` runs of one fixture with and without the suspected setting") but names no runner or directory, the record adds nothing, and the asker's standing rules forbid both `.scratch` and system temp, so choosing the location (or allowing the /tmp scratchpad) is a choice the records leave open. For the orch's convenience: the counts asked for fit the entry's caps (up to 5 `lym gate test` runs each of the red-first and farm .NET fixture tests in `./internal/gatecli`, and 5 direct builds split 3 without and 2 with DOTNET_CLI_WORKLOAD_UPDATE_NOTIFY_DISABLE=1), and (2) is a status report needing no answer.
- 12-08 11:32 settle by ly:AUTONOMY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's row
- 12-08 11:32 settle by ly:AUTONOMY: started an answerer for question #6861 from ly:dotnet-clr-crash-cause:darn, because the answerer-start row gives lym the start at the run's level
- 12-08 11:28 run-start by ly:DOBBY: started the run's first pass
- 12-08 11:28 board-write by ly:orch: changed T1 dotnet-clr-crash-cause: released, status draft → none
- 12-08 11:28 board-write by ly:orch: created T1 dotnet-clr-crash-cause (task)

## landing-batch-late-arrival

- 12-08 11:30 landing by ly:DOBBY: landing-batch-late-arrival: landed as ee92ee651a46
- 12-08 10:43 run-start by ly:DOBBY: started the run's first pass
- 12-08 09:33 board-write by ly:orch: changed T7 landing-batch-late-arrival: released, status draft → none
- 12-08 09:32 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-08 09:32 board-write by ly:orch: changed T7 landing-batch-late-arrival: profile none → solid
- 12-08 09:32 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-08 09:32 board-write by ly:orch: changed T7 landing-batch-late-arrival: handle E7 → T7, kind note → task, status none → draft

## E4 empty-diff-run-l-followup-a6354f

- 12-08 11:28 board-write by ly:orch: removed E4 empty-diff-run-l-followup-a6354f
- 12-08 10:27 board-write by operator: created E4 empty-diff-run-l-followup-a6354f (note)

## autonomy-draft-offer-calm

- 12-08 11:26 landing by ly:DOBBY: autonomy-draft-offer-calm: landed as abfb7a05db10
- 12-08 11:26 board-write by operator: removed T9 autonomy-draft-offer-calm
- 12-08 11:13 settle by ly:AUTONOMY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's row
- 12-08 11:13 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-08 11:13 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-08 11:13 settle by arbiter: circling continue: Code-Bouncer round 1, because Arbiter ruling on F4: option (b), a burst of drafts shares one offer. The operator's own words in the board entry, 'one shared offer would do, it need not be sent at once', reach drafts written minutes apart in one triage; the per-tick batch leaves the observed eight-draft case as up to eight offers. Fixer: every waiting offer falls due together once no waiting offer has changed for offerQuietWindow; a cap of three windows on an offer's own wait keeps a draft edited without end from starving the rest, and at the cap every waiting offer whose own wait reached the window goes out in the one forward. Update offerDrafts' doc, doc.go, docs/overview.md where they describe the wait, and add the staggered-drafts case and the cap case to TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull; the proof is the tier1 run over ./internal/autonomyengine.
- 12-08 10:57 run-start by ly:DOBBY: started the run's first pass
- 12-08 09:34 board-write by ly:orch: changed T9 autonomy-draft-offer-calm: released, status draft → none
- 12-08 09:34 board-write by ly:orch: created T9 autonomy-draft-offer-calm (task)

## R3 reed-bar-load-after

- 12-08 11:20 board-write by ly:orch: removed R3 reed-bar-load-after
- 12-07 20:09 board-write by ly:orch: merged E5 reed-status-bar-followup-458f2e into reed-bar-load-after
- 12-07 18:37 board-write by ly:triage: changed R3 reed-bar-load-after: triage_skip, because R3 reed-bar-load-after: triage_skip rule, the note waits on an install and live load conditions outside this machine's agents.

## farm-dotnet-fixture-clr-crash

- 12-08 11:19 landing by ly:DOBBY: farm-dotnet-fixture-clr-crash: landed as 00c04d2fe812
- 12-08 11:19 board-write by operator: removed T3 farm-dotnet-fixture-clr-crash
- 12-08 11:08 settle by ly:AUTONOMY: relayed ly:orch's answer to question #6850 to ly:farm-dotnet-fixture-clr-crash:darn, because the orch answered the forward of the question
- 12-08 11:07 settle by ly:orch: decision add: No test seam, because The crash is the SDK's dotnet.dll under load (also seen off-farm), not lym's; the umask sibling has the same defect and the same fix, so leaving it out would leave the same flake.
- 12-08 11:07 settle by ly:AUTONOMY: handed question #6850 on to ly:orch, because the answerer escalated: The request is to record a 'No test seam' decision, and an answerer never records a decision. The run's records do not state one either: the decision record's Decisions, Scope and Constraints sections are empty and it has no Added after Discussion entries. The entry body's last paragraph allows the main plan: "decide whether the test should hold up against a crash rerun, ... by asserting on the farm attempt rather than the host that ran last". It names only TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks, though. Adding TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests widens the run's scope. Whether a CLR crash that no test can force exempts the change from the red-first check is a design choice the record leaves open. The orch decides both: whether to record the No test seam entry, and whether to include the umask sibling test.
- 12-08 11:07 settle by ly:AUTONOMY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's row
- 12-08 11:07 settle by ly:AUTONOMY: started an answerer for question #6850 from ly:farm-dotnet-fixture-clr-crash:darn, because the answerer-start row gives lym the start at the run's level
- 12-08 11:04 run-start by ly:DOBBY: started the run's first pass
- 12-08 09:58 board-write by ly:orch: changed T3 farm-dotnet-fixture-clr-crash: released, status draft → none
- 12-08 09:58 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-08 09:58 board-write by ly:orch: changed T3 farm-dotnet-fixture-clr-crash: profile none → light
- 12-08 09:58 board-write by ly:orch: changed T3 farm-dotnet-fixture-clr-crash: handle B1 → T3, kind note → task, status none → draft

## parent-overrides-arbiter-hold

- 12-08 11:04 landing by ly:DOBBY: parent-overrides-arbiter-hold: landed as 9616112f5359
- 12-08 11:04 board-write by operator: removed T5 parent-overrides-arbiter-hold
- 12-08 10:32 run-start by ly:DOBBY: started the run's first pass
- 12-08 09:33 board-write by ly:orch: changed T5 parent-overrides-arbiter-hold: released, status draft → none
- 12-08 09:32 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-08 09:32 board-write by ly:orch: changed T5 parent-overrides-arbiter-hold: profile none → light
- 12-08 09:32 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-08 09:32 board-write by ly:orch: changed T5 parent-overrides-arbiter-hold: handle E2 → T5, kind note → task, status none → draft

## raddle-fewer-larger-tasks

- 12-08 10:58 landing by ly:DOBBY: raddle-fewer-larger-tasks: landed as f073028fa405
- 12-08 10:58 board-write by operator: removed T6 raddle-fewer-larger-tasks
- 12-08 10:38 run-start by ly:DOBBY: started the run's first pass
- 12-08 09:33 board-write by ly:orch: changed T6 raddle-fewer-larger-tasks: released, status draft → none
- 12-08 09:32 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-08 09:32 board-write by ly:orch: changed T6 raddle-fewer-larger-tasks: profile none → light
- 12-08 09:32 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-08 09:32 board-write by ly:orch: changed T6 raddle-fewer-larger-tasks: handle E4 → T6, kind note → task, status none → draft

## area-to-tenter

- 12-08 10:45 landing by ly:DOBBY: area-to-tenter: landed as 662f724f226f
- 12-08 10:29 settle by ly:AUTONOMY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's row
- 12-08 10:29 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-08 10:29 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-2
- 12-08 10:29 settle by arbiter: circling accept: Code-Bouncer round 2, because Arbiter: F9 (carries F5) ruled — accept the integration-test gap TestArea's removal leaves, as ruling arbiter-r1-373cde already does with follow-up note area-to-tenter-followup-373cde; no fixer work. BLOCKING F10 is fixed in e49c1d305 with the review's exact replacement text, and the round-2 verification closed it; the ledger holds no open BLOCKING entry and the live gate is not red.
- 12-08 10:23 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-08 10:23 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-08 10:23 settle by arbiter: circling continue: Code-Bouncer round 1, because Arbiter: F5 ruled — accept the integration-test gap TestArea's removal leaves; the record removes the tests that need a Landlock domain and makes every area start refuse until lym calls tenter, so no started area can host them now; no fixer work. Continue so round 2 re-reviews the round-1 fixes of the open BLOCKING F1 and F2-F4, F6-F8.
- 12-08 09:58 settle by ly:AUTONOMY: relayed ly:orch's answer to question #6834 to ly:area-to-tenter:darn, because the orch answered the forward of the question
- 12-08 09:57 settle by ly:orch: decision add: Keep the symlink-free open family; remove only Landlock and seccomp, because Narrower reading: the record's removal list is introduced as parts that build or apply a Landlock or seccomp restriction, which these opens do not; dropping them would weaken parts the record keeps (Slack relay, creel dial, reed attach, supervisor).
- 12-08 09:57 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-08 09:57 settle by ly:AUTONOMY: handed question #6834 on to ly:orch, because the answerer escalated: The record contradicts itself here, so settling it is a design choice the record leaves open. Idea bullet 1 of the decision record names `OpenBeneath` and `OpenRegularBeneath` for removal, but it introduces that list as parts "that build or apply a Landlock or seccomp restriction", and per the asker these are openat2 RESOLVE_BENEATH|NO_SYMLINKS opens that apply neither. Idea bullet 2 keeps the Slack relay, the supervisor and reed's view of the area, and the asker reports that those, creel's dial and areaengine.HubConfig are built on these opens. The record does not say whether those kept callers should switch to plain opens, be rewritten, or keep the symlink-free open family, which is what the asker recommends. Keeping the family would go against the record's explicit list. Dropping it would weaken parts the record keeps. The record also leaves open the asker's other plans: turning PathGrant's Landlock access mask into access names, dropping tools/machinecost's -landlock probe, and keeping CheckLegacyTIOCSTI and the /proc Seccomp_filters reads. The orch should settle these and record the answer with lym loom decision add.
- 12-08 09:57 settle by ly:AUTONOMY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's row
- 12-08 09:57 settle by ly:AUTONOMY: started an answerer for question #6834 from ly:area-to-tenter:darn, because the answerer-start row gives lym the start at the run's level
- 12-08 09:54 run-start by ly:DOBBY: started the run's first pass
- 12-08 09:38 board-write by ly:orch: changed T10 area-to-tenter: released
- 12-08 09:38 board-write by ly:orch: changed T10 area-to-tenter: released, status draft → none
- 12-08 09:38 board-write by ly:orch: changed T10 area-to-tenter: profile none → solid, triage_skip
- 12-08 09:38 board-write by ly:orch: changed T10 area-to-tenter: handle E3 → T10, kind note → task, status none → draft
- 12-08 09:37 board-write by ly:orch: changed E3 area-to-tenter: body, brief, labels, project none → closed-area, title; merged T10 area-remove-landlock into area-to-tenter
- 12-08 09:37 board-write by ly:orch: changed E3 area-to-tenter: depends_on
- 12-08 09:37 board-write by ly:orch: changed E3 area-to-tenter: depends_on
- 12-08 08:45 board-write by ly:orch: changed E3 area-to-tenter: labels
- 12-08 08:45 board-write by ly:orch: changed E3 area-to-tenter: body; merged B1 area-grants-inside-writable into area-to-tenter
- 12-08 08:45 board-write by ly:orch: changed E3 area-to-tenter: body
- 12-08 08:08 board-write by ly:orch: changed E3 area-to-tenter: body
- 12-07 17:42 board-write by ly:orch: changed E3 area-to-tenter: body, because tenter froze loomyard at 9a1d2a46c7a8
- 12-07 17:26 board-write by ly:triage: changed E3 area-to-tenter: triage_skip, because Note area-to-tenter waits on something outside this machine's agents (tenter's release), so triage sets triage_skip.
- 12-07 17:25 board-write by ly:orch: changed E3 area-to-tenter: body, because Operator: tenter reuses lym Landlock code
- 12-07 17:22 board-write by ly:orch: created E3 area-to-tenter (note), because Operator 2026-12-07: loomyard itself removes the area code tenter takes over

## drift-judge-guard-attribution

- 12-08 10:40 landing by ly:DOBBY: drift-judge-guard-attribution: landed as ae67839366f8
- 12-08 09:33 run-start by ly:DOBBY: started the run's first pass
- 12-08 09:33 board-write by ly:orch: changed T1 drift-judge-guard-attribution: released, status draft → none
- 12-08 09:32 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-08 09:32 board-write by ly:orch: created T1 drift-judge-guard-attribution (task); merged B1 drift-judge-guard-misattributes into drift-judge-guard-attribution; merged B6 drift-guard-config-reconcile into drift-judge-guard-attribution

## empty-diff-run-loses-report

- 12-08 10:39 landing by ly:DOBBY: empty-diff-run-loses-report: landed as 67cf8e0c0641
- 12-08 10:27 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-08 10:27 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-08 10:27 settle by arbiter: circling continue: Code-Bouncer round 1, because Arbiter ruling on F3: accept the gap. This run does not make a study run's report land as a file. The empty landing is mailed to the parent, and the description is committed in the run's records, so no report is lost. Setting a report_dir for every docs-profile darn run is a design choice the board entry leaves open, so it is filed as a follow-up board note. The fixer's only F3 work is to correct the change description's Design decisions bullet on darn.report_dir: say the docs profile sets no report_dir, so that passage does not reach the reported case, and that landing a study report as a file is left to a follow-up. Continuing also gives the round-1 F1 redesign a fresh review, as the judge's CONTINUE verdict asks.
- 12-08 10:25 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-08 10:10 run-start by ly:DOBBY: started the run's first pass
- 12-08 09:33 board-write by ly:orch: changed T4 empty-diff-run-loses-report: released, status draft → none
- 12-08 09:32 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-08 09:32 board-write by ly:orch: changed T4 empty-diff-run-loses-report: profile none → light
- 12-08 09:32 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-08 09:32 board-write by ly:orch: changed T4 empty-diff-run-loses-report: handle B4 → T4, kind note → task, status none → draft

## E3 area-to-tenter-followup-373cde

- 12-08 10:23 board-write by operator: created E3 area-to-tenter-followup-373cde (note)

## dobby-live-driver-noise

- 12-08 10:10 landing by ly:DOBBY: dobby-live-driver-noise: landed as 9fa30290371d
- 12-08 10:10 board-write by operator: removed T2 dobby-live-driver-noise
- 12-08 09:54 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-08 09:33 run-start by ly:DOBBY: started the run's first pass
- 12-08 09:33 board-write by ly:orch: changed T2 dobby-live-driver-noise: released, status draft → none
- 12-08 09:32 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-08 09:32 board-write by ly:orch: created T2 dobby-live-driver-noise (task); merged B3 prime-dobby-drives-beam-members into dobby-live-driver-noise; merged B5 run-watch-transient-wt-create into dobby-live-driver-noise

## decision-add-leading-fence

- 12-08 09:56 landing by ly:DOBBY: decision-add-leading-fence: landed as 8baf374e702e
- 12-08 09:56 board-write by operator: removed T3 decision-add-leading-fence
- 12-08 09:33 run-start by ly:DOBBY: started the run's first pass
- 12-08 09:33 board-write by ly:orch: changed T3 decision-add-leading-fence: released, status draft → none
- 12-08 09:32 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-08 09:32 board-write by ly:orch: changed T3 decision-add-leading-fence: profile none → light
- 12-08 09:32 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-08 09:32 board-write by ly:orch: changed T3 decision-add-leading-fence: handle B2 → T3, kind note → task, status none → draft

## R2 area-trial-lyt

- 12-08 09:38 board-write by ly:orch: changed R2 area-trial-lyt: depends_on
- 12-08 08:39 board-write by ly:orch: changed R2 area-trial-lyt: depends_on
- 12-07 17:22 board-write by ly:orch: changed R2 area-trial-lyt: parked, because Operator said R2 waits long since tenter takes over

## T10 area-remove-landlock

- 12-08 09:37 board-write by ly:orch: changed T10 area-remove-landlock: released
- 12-08 09:37 board-write by ly:orch: changed T10 area-remove-landlock: released, status draft → none
- 12-08 09:37 board-write by ly:orch: created T10 area-remove-landlock (task)

## E1 research-strand-no-source

- 12-08 09:13 board-write by ly:orch: changed E1 research-strand-no-source: depends_on
- 12-08 09:13 board-write by ly:orch: created E1 research-strand-no-source (note)

## account-pick-absent-window

- 12-08 08:21 landing by ly:DOBBY: account-pick-absent-window: landed as 9ed257bc98e6
- 12-08 08:21 board-write by operator: removed T1 account-pick-absent-window
- 12-08 08:11 settle by ly:AUTONOMY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's row
- 12-08 08:11 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-08 08:11 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-08 08:11 settle by arbiter: circling continue: Code-Bouncer round 1, because Arbiter ruling on F1: the rescaled factors change what a hub-set claude.pacing.weights value does, so PATTERN-config-layers' reinterpretation rule binds the hub base file; the fixer adds a flag-only Reinterpretation on the claude module's row (internal/shuttleengines/shuttleengines.go) that flags a hub base claude.yaml setting pacing.weights with a way forward naming the new scales. No machine-file load warning: the PATTERN touches no machine file and an unmarked warning would fire on every later deliberate setting. F2's one-way door stands.
- 12-08 07:54 run-start by ly:DOBBY: started the run's first pass
- 12-08 07:54 board-write by ly:orch: changed T1 account-pick-absent-window: released, status draft → none
- 12-08 07:54 board-write by ly:orch: created T1 account-pick-absent-window (task)

## B1 area-grants-inside-writable

- 12-08 08:08 board-write by ly:orch: created B1 area-grants-inside-writable (note)

## gate-budget-host-load

- 12-08 07:59 landing by ly:DOBBY: gate-budget-host-load: landed as c4a339413bb3
- 12-08 07:59 board-write by operator: removed T2 gate-budget-host-load
- 12-08 07:40 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-08 07:29 settle by ly:AUTONOMY: relayed the answerer's answer to question #6770 to ly:gate-budget-host-load:darn, because the answerer answered within the run's records
- 12-08 07:29 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-08 07:28 settle by ly:AUTONOMY: started an answerer for question #6770 from ly:gate-budget-host-load:darn, because the answerer-start row gives lym the start at the run's level
- 12-07 20:42 run-start by ly:DOBBY: started the run's first pass
- 12-07 18:28 board-write by ly:orch: changed T2 gate-budget-host-load: released, status draft → none, because Draft offer: no operator hold in body
- 12-07 18:28 board-write by ly:orch: changed T2 gate-budget-host-load: depends_on, because Draft offer: no operator hold in body; wait on gate-label tasks
- 12-07 18:28 board-write by ly:orch: changed T2 gate-budget-host-load: body, because Issue #420 part moved to farm-uv-go-tiers, which covers the same farm-skip handling
- 12-07 18:27 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-07 18:27 board-write by ly:triage: changed T2 gate-budget-host-load: body, handle B1 → T2, kind note → task, labels, profile none → solid, recipe none → darn, status none → draft; merged E2 redfirst-dotnet-followup-6eba2d into gate-budget-host-load, because Triage: notes B1 gate-budget-host-load, B3 farm-gate-capability-skips and E2 redfirst-dotnet-followup-6eba2d all touch lym gate test (internal/gatecli), so they form one package group of three, which becomes one darn task.

## P4 typescript

- 12-07 20:50 board-write by ly:orch: removed P4 typescript
- 12-07 15:57 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row

## P2 autonomy

- 12-07 20:50 board-write by ly:orch: removed P2 autonomy
- 12-07 19:45 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-07 16:10 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-07 15:57 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row

## test-dash-core-dumps

- 12-07 20:42 landing by ly:DOBBY: test-dash-core-dumps: landed as 03fd198054b9
- 12-07 20:30 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-07 20:13 run-start by ly:DOBBY: started the run's first pass
- 12-07 17:31 board-write by ly:orch: changed T1 test-dash-core-dumps: depends_on, because Both change gate packages
- 12-07 17:27 board-write by ly:orch: changed T1 test-dash-core-dumps: released, status draft → none, because Draft offer: no operator hold in body
- 12-07 17:27 board-write by ly:orch: changed T1 test-dash-core-dumps: depends_on, because Draft offer: no operator hold in body; wait on gate-label tasks running or released
- 12-07 17:26 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-07 17:26 board-write by ly:triage: changed T1 test-dash-core-dumps: body, handle B1 → T1, kind note → task, labels, profile none → solid, recipe none → darn, status none → draft; merged E2 gate-report-test-counts into test-dash-core-dumps, because Notes test-dash-core-dumps and gate-report-test-counts both touch the gate package; a group of two becomes one bundled darn task, profile solid.
- 12-07 16:39 board-write by ly:orch: created B1 test-dash-core-dumps (note)

## shellguard-interpreter-edit

- 12-07 20:34 landing by ly:DOBBY: shellguard-interpreter-edit: landed as 70df838fef31
- 12-07 20:34 board-write by operator: removed T3 shellguard-interpreter-edit
- 12-07 20:10 run-start by ly:DOBBY: started the run's first pass
- 12-07 20:09 run-start by ly:DOBBY: started the run's first pass
- 12-07 20:09 board-write by ly:orch: changed T3 shellguard-interpreter-edit: released, status draft → none
- 12-07 20:09 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-07 20:09 board-write by ly:orch: changed T3 shellguard-interpreter-edit: profile none → light
- 12-07 20:09 board-write by ly:orch: changed T3 shellguard-interpreter-edit: handle B1 → T3, kind note → task, status none → draft

## burler-fix-gate-halt-reason

- 12-07 20:27 landing by ly:DOBBY: burler-fix-gate-halt-reason: landed as 54c5fd73f1a7
- 12-07 20:27 board-write by operator: removed T4 burler-fix-gate-halt-reason
- 12-07 20:09 run-start by ly:DOBBY: started the run's first pass
- 12-07 20:09 board-write by ly:orch: changed T4 burler-fix-gate-halt-reason: released, status draft → none
- 12-07 20:09 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-07 20:09 board-write by ly:orch: changed T4 burler-fix-gate-halt-reason: profile none → light
- 12-07 20:09 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-07 20:09 board-write by ly:orch: changed T4 burler-fix-gate-halt-reason: handle B2 → T4, kind note → task, status none → draft

## quarry-typescript-alphabet

- 12-07 20:14 landing by ly:DOBBY: quarry-typescript-alphabet: landed as 2881ea1a2206
- 12-07 19:46 run-start by ly:DOBBY: started the run's first pass

## nudge-reply-read-followup-5daf36

- 12-07 20:05 landing by ly:DOBBY: nudge-reply-read-followup-5daf36: landed as 6154d214e0d2
- 12-07 19:45 run-start by ly:DOBBY: started the run's first pass
- 12-07 19:45 board-write by ly:orch: changed T4 nudge-reply-read-followup-5daf36: released, status draft → none
- 12-07 19:45 board-write by ly:orch: changed T4 nudge-reply-read-followup-5daf36: profile none → light
- 12-07 19:45 board-write by ly:orch: changed T4 nudge-reply-read-followup-5daf36: handle E1 → T4, kind note → task, status none → draft
- 12-07 17:07 board-write by operator: created E1 nudge-reply-read-followup-5daf36 (note)

## claude-statusline-cost

- 12-07 20:04 landing by ly:DOBBY: claude-statusline-cost: landed as 31ac2c92c399
- 12-07 19:49 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-07 19:27 run-start by ly:DOBBY: started the run's first pass
- 12-07 19:27 board-write by ly:orch: changed T3 claude-statusline-cost: released, status draft → none
- 12-07 19:26 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-07 19:26 board-write by ly:triage: changed T3 claude-statusline-cost: body, handle E2 → T3, kind note → task, labels, profile none → solid, recipe none → darn, status none → draft; merged E4 reed-status-bar-followup-1469d0 into claude-statusline-cost, because Triage: E2 claude-statusline-cost and E4 reed-status-bar-followup-1469d0 describe the same work in the claude status line command, so the group of two becomes one bundled darn task.

## typescript-red-first-docs

- 12-07 19:47 landing by ly:DOBBY: typescript-red-first-docs: landed as 7b7904cdd67e
- 12-07 19:36 settle by ly:AUTONOMY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's row
- 12-07 19:36 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-07 19:36 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-07 19:36 settle by arbiter: circling accept: Code-Bouncer round 1, because Arbiter ruling on F3 (redfirst-build-trigger-wider-than-d10): keep the root-or-tier-dir build trigger. The board entry names the worktree build as running 'when the linked directory is missing', and the link reads the worktree root and each tier's dir, as linkVirtualEnvironments already did on main. A root-only trigger would build, then fail on a hub whose packages sit in a tier's dir. The docs already say the same, so no fixer work is left. F1, the only BLOCKING finding, is closed by the verifier, and the live gate is not red.
- 12-07 19:04 run-start by ly:DOBBY: started the run's first pass

## P1 python

- 12-07 19:28 board-write by ly:orch: removed P1 python
- 12-07 15:57 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row

## E6 farm-uv-go-tiers-followup-1e9e5f

- 12-07 19:26 board-write by ly:triage: changed E6 farm-uv-go-tiers-followup-1e9e5f: triage_skip, because Triage: E6 needs the operator to set hub-wide config and pair the farm, so it takes a skip write.
- 12-07 19:07 board-write by operator: created E6 farm-uv-go-tiers-followup-1e9e5f (note)

## E5 reed-status-bar-followup-458f2e

- 12-07 19:26 board-write by ly:triage: changed E5 reed-status-bar-followup-458f2e: triage_skip, because Triage: E5 needs manual measurement on the hub by the operator, so it takes a skip write.
- 12-07 19:00 board-write by operator: created E5 reed-status-bar-followup-458f2e (note)

## farm-uv-go-tiers

- 12-07 19:23 landing by ly:DOBBY: farm-uv-go-tiers: landed as 201c69ff8cee
- 12-07 19:16 settle by ly:AUTONOMY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's row
- 12-07 19:16 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-07 19:16 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-2
- 12-07 19:16 settle by arbiter: circling accept: Code-Bouncer round 2, because Arbiter ruling on F12: accept the gap, as ruling arbiter-r1-1e9e5f already does; the documented gate.farm.toolchains route is the run's deliverable for the entry's first idea, and setting the hub-wide key is the follow-up board note farm-uv-go-tiers-followup-1e9e5f. F12 leaves no fixer work. BLOCKING F13 and F14 are closed by 8cf3297af and 930280fe7 (verified: run.go 999 lines, tierrun.go 1064 at its ratchet entry; report names the same host), and the live gate is not red.
- 12-07 19:07 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-07 19:07 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-07 19:07 settle by arbiter: circling continue: Code-Bouncer round 1, because Arbiter ruling on F2: the documented route (a Go hub names python and typescript in gate.farm.toolchains) is the run's deliverable for the entry's first idea; setting this hub's hub-wide key is follow-up work outside the run. F2 leaves no fixer work. Round 1 still holds open BLOCKING F1 and gating F4/F5, which the fixer has already addressed in commits fa9ad0812..3da1dbad2, so round 2 re-reviews them.
- 12-07 18:47 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-07 18:39 run-start by ly:DOBBY: started the run's first pass
- 12-07 18:37 board-write by ly:orch: changed T4 farm-uv-go-tiers: body
- 12-07 18:27 board-write by ly:orch: changed T4 farm-uv-go-tiers: body, issues, title; merged B3 farm-gate-capability-skips into farm-uv-go-tiers, because Full autonomy: issue #420 is the same farm-skip handling in placeRun as T4, which has not started
- 12-07 17:31 board-write by ly:orch: changed T4 farm-uv-go-tiers: released, status draft → none, because Full autonomy release: it keeps Neve overloaded; no operator hold
- 12-07 17:31 board-write by ly:orch: created T4 farm-uv-go-tiers (task), because Full autonomy: gate bug doubling every tier1/tier2 run onto Neve

## reed-status-bar-cost

- 12-07 19:18 landing by ly:DOBBY: reed-status-bar-cost: landed as 59ce71b62b56
- 12-07 19:04 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-07 19:04 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-2
- 12-07 19:04 settle by arbiter: circling accept: Code-Bouncer round 2, because Round 2 APPROVED, no BLOCKING finding, gate green. Rulings: F1 keeps the narrowing to reed's tmux bars per ruling arbiter-r1-1469d0 (follow-up note filed); F2 accepts the missing after-load figure per ruling arbiter-r1-458f2e (follow-up note filed). Neither leaves fixer work.
- 12-07 19:00 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-07 19:00 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-07 19:00 settle by arbiter: circling continue: Code-Bouncer round 1
- 12-07 18:57 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-07 18:20 run-start by ly:DOBBY: started the run's first pass
- 12-07 17:39 board-write by ly:orch: changed T5 reed-status-bar-cost: body, because Operator decision: reed watchdog pushes the bars
- 12-07 17:33 board-write by ly:orch: changed T5 reed-status-bar-cost: released, status draft → none, because Operator go-ahead: Ja, slipp det
- 12-07 17:33 board-write by ly:orch: created T5 reed-status-bar-cost (task), because Operator approved: status bars load Neve and lag typing in reed

## npm-lock-dependency-kind

- 12-07 19:04 landing by ly:DOBBY: npm-lock-dependency-kind: landed as 8805758c1f90
- 12-07 18:56 settle by ly:AUTONOMY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's row
- 12-07 18:56 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-07 18:56 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-07 18:56 settle by arbiter: circling accept: Code-Bouncer round 1, because Arbiter ruling F2: accept the substitution of vitest 5.1.2's @rolldown/binding-* and lightningcss-* platform packages for D13's named esbuild and rollup entries; they test the same farm-platform selection rule, so the criterion's intent holds. F1, the round's one BLOCKING finding, is fixed in f2fc57ce6 and closed by the verifier; F3-F7 are fixed in 3a0b718a7..cbf5e854e. No fixer work remains.
- 12-07 18:07 settle by ly:AUTONOMY: relayed ly:orch's answer to question #6725 to ly:npm-lock-dependency-kind:darn, because the orch answered the forward of the question
- 12-07 18:07 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-07 18:06 settle by ly:AUTONOMY: handed question #6725 on to ly:orch, because the answerer escalated: The records do not settle it; the asker needs the orch. Open risks gives the step to the parent: "the parent arranges an official Node distribution on the machine before the Weave row". The arbiter's F1 entry ("once the parent has arranged the official Node 20+ distribution before the Weave row") says the same, and it says no run agent makes a machine-wide Node install. The run is in Darn-Write and Node is still missing, so the condition the record assumes does not hold. Option (a) needs the parent to install Node, which an answerer cannot arrange or promise. Option (b) changes the record's acceptance criteria: D13's recorded lock (PATTERN-test-stand-ins) and D14's real-npm test would be held or deferred. F1 states fallbacks for false npm facts, not for missing Node. Two cases hold: the choice between (a) and (b) is a design choice the record leaves open, and (b) would cut the acceptance the run's scope names. Only the orch can install Node or record the deferral.
- 12-07 18:06 settle by ly:AUTONOMY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's row
- 12-07 18:06 settle by ly:AUTONOMY: started an answerer for question #6725 from ly:npm-lock-dependency-kind:darn, because the answerer-start row gives lym the start at the run's level
- 12-07 18:04 run-start by ly:DOBBY: started the run's first pass
- 12-07 15:57 board-write by ly:orch: changed T15 npm-lock-dependency-kind: depends_on

## E4 reed-status-bar-followup-1469d0

- 12-07 19:00 board-write by operator: created E4 reed-status-bar-followup-1469d0 (note)

## autonomy-mail-noise

- 12-07 18:59 landing by ly:DOBBY: autonomy-mail-noise: landed as 687d73433072
- 12-07 18:59 board-write by operator: removed T13 autonomy-mail-noise
- 12-07 18:35 settle by ly:AUTONOMY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's row
- 12-07 18:35 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-07 18:35 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-07 18:35 settle by arbiter: circling accept: Code-Bouncer round 1, because Arbiter ruling on F2: keep the trigger that starts a wait on every relayed answer, orch's or answerer's; the entry names no way to tell a wait answer, the bound and an agent post end the wait. F1, the only BLOCKING finding, is closed by the verifier; the live gate is green; the ruling leaves no fixer work.
- 12-07 17:49 run-start by ly:DOBBY: started the run's first pass
- 12-07 16:19 board-write by ly:orch: changed T13 autonomy-mail-noise: body, title; merged E1 quiet-notice-before-nudge into autonomy-mail-noise
- 12-07 16:10 board-write by ly:orch: changed T13 autonomy-mail-noise: title
- 12-07 16:10 board-write by ly:orch: changed T13 autonomy-mail-noise: released, status draft → none
- 12-07 16:10 board-write by ly:orch: changed T13 autonomy-mail-noise: depends_on
- 12-07 16:10 board-write by ly:orch: created T13 autonomy-mail-noise (task)

## area-claude-state-home

- 12-07 18:51 landing by ly:DOBBY: area-claude-state-home: landed as 03cb07113b8a
- 12-07 18:51 board-write by operator: removed T11 area-claude-state-home
- 12-07 17:39 run-start by ly:DOBBY: started the run's first pass
- 12-07 17:22 board-write by ly:orch: changed T11 area-claude-state-home: body, because tenter D7 leaves Claude state home on lym side; record the design ten:orch sent
- 12-07 15:57 board-write by ly:orch: changed T11 area-claude-state-home: released, status draft → none
- 12-07 15:57 board-write by ly:orch: changed T11 area-claude-state-home: profile none → light
- 12-07 15:57 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-07 15:57 board-write by ly:orch: changed T11 area-claude-state-home: handle E2 → T11, kind note → task, status none → draft
- 12-07 15:51 board-write by ly:orch: changed E2 area-claude-state-home: depends_on
- 12-07 15:51 board-write by ly:orch: created E2 area-claude-state-home (note)

## farm-pair-venv-warning

- 12-07 18:39 landing by ly:DOBBY: farm-pair-venv-warning: landed as 3c4a5e53e0bd
- 12-07 18:09 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-07 17:11 run-start by ly:DOBBY: started the run's first pass
- 12-07 15:57 board-write by ly:orch: changed T12 farm-pair-venv-warning: depends_on
- 12-07 15:57 board-write by ly:orch: changed T12 farm-pair-venv-warning: released, status draft → none
- 12-07 15:57 board-write by ly:orch: changed T12 farm-pair-venv-warning: profile none → light
- 12-07 15:57 board-write by ly:orch: changed T12 farm-pair-venv-warning: handle E4 → T12, kind note → task, status none → draft
- 12-07 15:55 board-write by ly:orch: created E4 farm-pair-venv-warning (note)

## redfirst-dotnet-clr-crash

- 12-07 18:30 landing by ly:DOBBY: redfirst-dotnet-clr-crash: landed as 0577e3f5334a
- 12-07 17:36 settle by ly:AUTONOMY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's row
- 12-07 17:36 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-07 17:36 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-07 17:35 settle by arbiter: circling continue: Code-Bouncer round 1, because Arbiter ruling on F2: revert the gate-wide rerun of a crashed shared build to main's single build run; keep the red-first crash wording (noTestRanReason, crashSignalOf), its unit-test row and TestGateRedFirst_Dotnet's crash check. The board entry asks the test to tell a crashed toolchain from a wrong verdict, which those parts do alone; the rerun changes lym gate test on every hub and a PATTERN entry with no recorded decision, so it is filed as a follow-up note for the operator.
- 12-07 16:15 run-start by ly:DOBBY: started the run's first pass
- 12-07 15:57 board-write by ly:orch: changed T8 redfirst-dotnet-clr-crash: released, status draft → none
- 12-07 15:57 board-write by ly:orch: changed T8 redfirst-dotnet-clr-crash: profile none → light
- 12-07 15:57 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-07 15:57 board-write by ly:orch: changed T8 redfirst-dotnet-clr-crash: handle B1 → T8, kind note → task, status none → draft

## proc-cgroup-reads

- 12-07 18:21 landing by ly:DOBBY: proc-cgroup-reads: landed as 5bb86c1bd240
- 12-07 18:21 board-write by operator: removed T10 proc-cgroup-reads
- 12-07 17:04 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-07 17:04 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-07 17:04 settle by arbiter: circling accept: Code-Bouncer round 1, because Arbiter ruling on F5 (decision, MEDIUM): the claim of fewer reads stands as structural; the change description already says no before/after counts were taken and that N scans per pass become at most one, and the survey's outcome lines state what the code does without a measured figure, so no fixer work is left. F1, the round's only BLOCKING finding, was confirmed fixed by the verifier; the live gate is green.
- 12-07 16:23 run-start by ly:DOBBY: started the run's first pass
- 12-07 15:57 board-write by ly:orch: changed T10 proc-cgroup-reads: released, status draft → none
- 12-07 15:57 board-write by ly:orch: changed T10 proc-cgroup-reads: profile none → light
- 12-07 15:57 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-07 15:57 board-write by ly:orch: changed T10 proc-cgroup-reads: handle B2 → T10, kind note → task, status none → draft
- 12-07 15:46 board-write by ly:orch: created B2 proc-cgroup-reads (note)

## typescript-scope-row

- 12-07 18:06 landing by ly:DOBBY: typescript-scope-row: landed as cc6d70794083
- 12-07 17:01 settle by ly:AUTONOMY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's row
- 12-07 17:01 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-07 17:01 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-07 17:01 settle by arbiter: circling accept: Code-Bouncer round 1, because Arbiter ruling on F5 (decision, LOW): keep the baseUrl resolution of an unmatched bare specifier in pathMapping.targets, since D9 says the reader follows the resolution the gate.build type check enforces, TypeScript resolves a non-relative name against baseUrl when set, and the addition only adds edges so a baseUrl-relative import cannot narrow the scope past its file. The ruling leaves no fixer work; the round holds no BLOCKING finding and its live gate is not red; F1-F4, F6 and F7 were fixed in round 1's fixer commits.
- 12-07 16:44 settle by ly:AUTONOMY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's row
- 12-07 15:46 run-start by ly:DOBBY: started the run's first pass

## pyt-septim-farm-trial

- 12-07 17:53 landing by ly:DOBBY: pyt-septim-farm-trial: landed as e54c26cf74de
- 12-07 17:10 settle by ly:AUTONOMY: mailed ly:orch the chase item with its orch instruction, because the orch verdict of the item's row
- 12-07 16:27 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-07 16:26 settle by piecer: the piecer settled the run-notice quiet|running|1796658898255475619 with nudge, because The dobby reported run pyt-septim-farm-trial idle 30m at Darn-Write. I nudged ly:pyt-septim-farm-trial:darn for its state; it answered (#6676) that it is waiting on ly:orch by design for the septim farm trial outcome, and the run status no longer shows a wait. The run is not broken; the wait is for orch to forward results.
- 12-07 15:55 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-07 15:53 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-07 15:51 settle by ly:AUTONOMY: relayed ly:orch's answer to question #6643 to ly:pyt-septim-farm-trial:darn, because the orch answered the forward of the question
- 12-07 15:51 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-07 15:50 settle by ly:AUTONOMY: handed question #6643 on to ly:orch, because the answerer escalated: The question needs another hub's state, which no record of this run holds. It asks for the trial's outcome: pyt:orch's final report, the lym faults it posted, and the python-project tasks the ly orch filed for them. The entry's Work list assigns those steps to pyt:orch and the ly orch ("pyt:orch posts every lym fault it meets, and a final report ..."; "The ly orch files each fault as a task in the `python` project"). This run's records carry none of it: the decision record restates the entry, its Scope, Decisions and Acceptance criteria sections are empty, the support log holds no interview, and the run has no plan. Whether the pyt darn run has started, finished or cannot run lives in pyt's hub and the ly orch's creel, so only the orch can send the outcome or tell the writer to name the runs as not yet made.
- 12-07 15:50 settle by ly:AUTONOMY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's row
- 12-07 15:50 settle by ly:AUTONOMY: started an answerer for question #6643 from ly:pyt-septim-farm-trial:darn, because the answerer-start row gives lym the start at the run's level
- 12-07 15:49 run-start by ly:DOBBY: started the run's first pass
- 12-07 15:49 board-write by ly:orch: changed T3 pyt-septim-farm-trial: body
- 12-07 15:48 board-write by ly:orch: changed T3 pyt-septim-farm-trial: depends_on
- 12-07 15:48 board-write by ly:orch: changed T3 pyt-septim-farm-trial: parked

## nudge-reply-read-by-lym

- 12-07 17:52 landing by ly:DOBBY: nudge-reply-read-by-lym: landed as 866ce68f4c73
- 12-07 17:07 settle by ly:AUTONOMY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's row
- 12-07 17:07 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-07 17:07 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-07 17:07 settle by arbiter: circling accept: Code-Bouncer round 1, because Arbiter ruling on F3: keep the change's scope as built. The dobby nudges and reads the reply for idle and row-overrun chases, which covers the reported case. The board entry's Idea leaves 'in the dobby or the piecer verbs' open. The quiet run notice and other piecer-taken stops are filed as follow-up work. The verifier closed F1 and F2. No BLOCKING finding is open and the live gate is green.
- 12-07 16:02 run-start by ly:DOBBY: started the run's first pass
- 12-07 15:57 board-write by ly:orch: changed T7 nudge-reply-read-by-lym: released, status draft → none
- 12-07 15:57 board-write by ly:orch: changed T7 nudge-reply-read-by-lym: profile none → light
- 12-07 15:57 board-write by ly:orch: changed T7 nudge-reply-read-by-lym: handle E3 → T7, kind note → task, status none → draft

## area-shell-bashrc

- 12-07 17:40 landing by ly:DOBBY: area-shell-bashrc: landed as 9a1d2a46c7a8
- 12-07 16:39 settle by ly:orch: hold lift
- 12-07 16:37 settle by ly:AUTONOMY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's row
- 12-07 16:36 settle by ly:orch: hold: Operator (2026-12-07): the closed area moves out of lym into tenter; held until the operator decides cancel or land, because tenter takes over the area's grant list
- 12-07 15:51 settle by ly:AUTONOMY: relayed ly:orch's answer to question #6644 to ly:area-shell-bashrc:darn, because the orch answered the forward of the question
- 12-07 15:51 settle by ly:orch: decision add: Default 4, the Claude Code state home, leaves this run, because Setting XDG_STATE_HOME on a Claude session also moves lym's own state dir for every lym call Claude's tools run, so it breaks the session; how Claude gets its own state home is a design choice the record does not make, and under full autonomy the narrower reading wins.
- 12-07 15:51 settle by ly:AUTONOMY: handed question #6644 on to ly:orch, because the answerer escalated: The question asks a design choice the record leaves open, and one option narrows the run's scope. The entry's Work line "Ship entries 1 to 6 as defaults" and default 4 ("An area session gets a Claude Code state home under the hub's area directory") require entry 4 to ship, but neither the entry nor the decision record says how Claude's state home is set when XDG_STATE_HOME also moves lym's own state dir; the record's Decisions and Constraints sections are empty. Deferring entry 4 behind a board note, or dropping it, departs from that Work line, and other routes (a Claude-specific variable, or lym resolving its state dir without XDG_STATE_HOME inside an area) are design choices the records do not make. The orch or operator has to choose.
- 12-07 15:51 settle by ly:AUTONOMY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's row
- 12-07 15:50 settle by ly:AUTONOMY: started an answerer for question #6644 from ly:area-shell-bashrc:darn, because the answerer-start row gives lym the start at the run's level
- 12-07 15:46 run-start by ly:DOBBY: started the run's first pass
- 12-07 15:46 board-write by ly:orch: changed T2 area-shell-bashrc: body, parked, profile light → solid, title

## E2 redfirst-dotnet-followup-6eba2d

- 12-07 17:36 board-write by operator: created E2 redfirst-dotnet-followup-6eba2d (note)

## E2 gate-report-test-counts

- 12-07 17:12 board-write by ly:orch: created E2 gate-report-test-counts (note), because Finding from pyt septim farm trial final report

## raddle-parent-approval

- 12-07 17:12 landing by ly:DOBBY: raddle-parent-approval: landed as 5324626c1929
- 12-07 17:10 settle by piecer: the piecer settled the run-notice quiet|running|1796660510274428879 with none, because The dobby stop said run raddle-parent-approval was running at Finalize with no agent activity for 47m32s. `lym loom status` now shows it at step 13 of 13 in Friction-Reflect as current producer, with last step "Finalize → done", state running, no error, no pause and no hand-back, so the run has moved on and the stop no longer holds. No verb was run.
- 12-07 15:47 run-start by ly:DOBBY: started the run's first pass
- 12-07 15:46 run-start by ly:DOBBY: started the run's first pass
- 12-07 15:46 board-write by ly:orch: changed T6 raddle-parent-approval: released, status draft → none
- 12-07 15:46 board-write by ly:orch: created T6 raddle-parent-approval (task)

## reed-typing-lag

- 12-07 17:11 landing by ly:DOBBY: reed-typing-lag: landed as 52575e07a7d3
- 12-07 16:33 settle by ly:orch: decision add: No bug fixed: this run reports the typing lag and fixes nothing, because The operator asked for an agent to find the cause of the lag; the fix is a later task once the report names it.
- 12-07 16:32 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-07 15:37 settle by ly:AUTONOMY: relayed ly:orch's answer to question #6630 to ly:reed-typing-lag:darn, because the orch answered the forward of the question
- 12-07 15:36 settle by ly:orch: decision add: Report only, no bug fixed, because The entry's Idea ends with the report naming the fix to make; a research profile run writes a report. The fix is a later task once the cause is known.
- 12-07 15:36 settle by ly:AUTONOMY: handed question #6630 on to ly:orch, because the answerer escalated: The decision record holds only the entry's body under Goal; its Scope, Decisions, Constraints and Acceptance criteria are empty, and the run has no plan. (1) Runner: the Idea asks for latency "drawn by an outer terminal" and names no runner. Measuring with a pty client that stands in for Konsole, and whether the operator runs a Konsole script on Neve, is a design choice the record leaves open. (2) Call budget: the Idea states the cases (1)-(4), "3 repeats of 200 keys" and "the 1-minute load recorded per call", but no number of gate calls or host; granting 5-6 calls with --host local would grant what the record does not state. (3) The entry is labelled bug and its Idea ends "The report names the case and the option that adds the lag, and the fix to make", which reads as report-only, but recording a "No bug fixed" decision is outside what an answerer may do, and whether to make the fix in this run would change the run's scope. Cases that hold: design choice left open, scope, and a decision to record.
- 12-07 15:36 settle by ly:AUTONOMY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's row
- 12-07 15:36 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-07 15:35 settle by ly:AUTONOMY: started an answerer for question #6630 from ly:reed-typing-lag:darn, because the answerer-start row gives lym the start at the run's level
- 12-07 15:26 run-start by ly:DOBBY: started the run's first pass
- 12-07 14:11 board-write by ly:orch: changed T1 reed-typing-lag: body
- 12-07 14:11 board-write by ly:orch: changed T1 reed-typing-lag: body
- 12-07 14:10 board-write by ly:orch: changed T1 reed-typing-lag: released, status draft → none
- 12-07 14:10 board-write by ly:orch: created T1 reed-typing-lag (task)

## farm-pair-per-host

- 12-07 16:54 landing by ly:DOBBY: farm-pair-per-host: landed as 867a6a1da07b
- 12-07 15:37 run-start by ly:DOBBY: started the run's first pass
- 12-07 15:37 board-write by ly:orch: changed T4 farm-pair-per-host: released, status draft → none
- 12-07 15:37 board-write by ly:orch: changed T4 farm-pair-per-host: profile none → light
- 12-07 15:37 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-07 15:37 board-write by ly:orch: changed T4 farm-pair-per-host: handle E2 → T4, kind note → task, status none → draft

## import-closure-n-followup-2745ef

- 12-07 16:23 landing by ly:DOBBY: import-closure-n-followup-2745ef: landed as eacf7df42dfb
- 12-07 16:02 run-start by ly:DOBBY: started the run's first pass
- 12-07 15:57 board-write by ly:orch: changed T5 import-closure-n-followup-2745ef: released, status draft → none
- 12-07 15:57 board-write by ly:orch: changed T5 import-closure-n-followup-2745ef: profile none → light
- 12-07 15:57 board-write by ly:orch: changed T5 import-closure-n-followup-2745ef: handle E1 → T5, kind note → task, status none → draft
- 12-07 15:40 board-write by operator: created E1 import-closure-n-followup-2745ef (note)

## area-claude-login-print

- 12-07 16:16 landing by ly:DOBBY: area-claude-login-print: landed as 10fa3286fa0f
- 12-07 15:46 run-start by ly:DOBBY: started the run's first pass
- 12-07 15:46 board-write by ly:orch: changed T9 area-claude-login-print: depends_on
- 12-07 15:46 board-write by ly:orch: changed T9 area-claude-login-print: body, parked, title

## R1 codex-web-hook-probe

- 12-07 15:55 board-write by ly:orch: changed R1 codex-web-hook-probe: handle T5 → R1, kind task → note, priority
- 12-07 15:46 board-write by ly:orch: changed T5 codex-web-hook-probe: parked

## import-closure-node-dist

- 12-07 15:46 landing by ly:DOBBY: import-closure-node-dist: landed as de2e1585c773
- 12-07 15:40 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-07 15:40 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-07 15:40 settle by arbiter: circling accept: Code-Bouncer round 1, because Arbiter rulings: F1 accepts the gap, since the diff sends bin/npm and bin/npx resolved as D12 asks and no row names node-dist yet; making them run on the farm is filed as follow-up work for the npm-lock part, which first runs npm there. F3 accepts the omission: importimpact holds no row literal and the exempt list's stale check refuses an entry that matches nothing. The round's other findings (F2, F4-F7) are fixed, no BLOCKING finding is open and the gate is green.
- 12-07 13:54 run-start by ly:DOBBY: started the run's first pass

## E4 area-design-round

- 12-07 15:46 board-write by ly:orch: removed E4 area-design-round

## gate-wait-session-limit

- 12-07 15:40 landing by ly:DOBBY: gate-wait-session-limit: landed as 72bcc63a6a84
- 12-07 15:40 board-write by operator: removed T6 gate-wait-session-limit
- 12-07 15:40 settle by ly:AUTONOMY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's row
- 12-07 14:16 settle by ly:AUTONOMY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's row
- 12-07 14:16 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-07 14:16 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-07 14:16 settle by arbiter: circling continue: Code-Bouncer round 2, because budget stop at round 2: the one open BLOCKING finding F7 (has-gate-waits-test-only-unlisted) is not deferred and the accept is closed at full; the fixer disputed it with a passing run of the test-only-code guard at a1c7cfd5c (Runner.HasGateWaits is reached, so an allowlist entry would be stale), so one more round lets the review verify the dispute and close F7
- 12-07 13:34 run-start by ly:DOBBY: started the run's first pass
- 12-07 13:33 board-write by ly:orch: changed T6 gate-wait-session-limit: released, status draft → none
- 12-07 13:33 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-07 13:33 board-write by ly:orch: changed T6 gate-wait-session-limit: profile none → solid
- 12-07 13:33 board-write by ly:orch: changed T6 gate-wait-session-limit: handle B2 → T6, kind note → task, status none → draft

## gate-poll-tree-change-restart

- 12-07 15:33 landing by ly:DOBBY: gate-poll-tree-change-restart: landed as 1183a61e24ba
- 12-07 15:33 board-write by operator: removed T7 gate-poll-tree-change-restart
- 12-07 13:38 run-start by ly:DOBBY: started the run's first pass
- 12-07 13:34 board-write by ly:orch: changed T7 gate-poll-tree-change-restart: released, status draft → none
- 12-07 13:33 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-07 13:33 board-write by ly:orch: changed T7 gate-poll-tree-change-restart: profile none → light
- 12-07 13:33 board-write by ly:orch: changed T7 gate-poll-tree-change-restart: handle B3 → T7, kind note → task, status none → draft

## agent-rc-on

- 12-07 15:27 landing by ly:DOBBY: agent-rc-on: landed as b343282e98da
- 12-07 15:27 board-write by operator: removed T4 agent-rc-on
- 12-07 13:33 run-start by ly:DOBBY: started the run's first pass
- 12-07 13:33 board-write by ly:orch: changed T4 agent-rc-on: released, status draft → none
- 12-07 13:33 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-07 13:33 board-write by ly:orch: changed T4 agent-rc-on: profile none → light
- 12-07 13:33 board-write by ly:orch: changed T4 agent-rc-on: handle B1 → T4, kind note → task, status none → draft

## counter-kind-registry

- 12-07 13:55 landing by ly:DOBBY: counter-kind-registry: landed as a1c7eff95456

## arbiter-held-stop-notice

- 12-07 13:38 landing by ly:DOBBY: arbiter-held-stop-notice: landed as 4403ead51948
- 12-07 13:38 board-write by operator: removed T8 arbiter-held-stop-notice

## Events with no entry

- 12-08 13:32 board-write by operator: removed T1 finalize-gate-sc-followup-6043ca; removed T3 hardener-any-repo
- 12-08 13:27 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `git-repo-compact-followup-06e775`; notes waiting: `git-repo-compact-followup-6c90cf`; notes gone: none, because E3 waits on the installed build's first daily compaction and is a measurement rather than code, so it got triage_skip; E2 is a new note alone in its group (reportengine and gatecli reading origin's archive tags), so it waits for a later line.
- 12-08 13:27 settle by ly:AUTONOMY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's row
- 12-08 12:55 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `compaction-after-figures`; notes waiting: none; notes gone: none, because R3 compaction-after-figures is a measurement that can run only after the open task git-repo-compaction lands and its first daily compaction has run, so it is not for now; I set triage_skip on it and made no task.
- 12-08 12:39 settle by ly:AUTONOMY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's row
- 12-08 12:34 board-write by operator: changed R2 area-trial-lyt: depends_on; changed E1 area-network-policy: depends_on; removed T2 lym-calls-tenter; removed T3 dobby-cpu-cost; removed T1 dotnet-workload-notify-off; removed T4 statusline-account-name
- 12-08 12:27 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `lym-calls-tenter-followup-083fbf`; notes waiting: `finalize-gate-sc-followup-6043ca`, `dobby-cpu-cost-followup-4195df`; notes gone: none, because Each note touches a different package (gate, config, dobby) and none is due, so E2 and E4 are single-note groups that wait for a later line. E3 waits on a tenter release that exports a socket-only access name, work of the tenter hub, so it got a triage_skip.
- 12-08 12:27 settle by ly:AUTONOMY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's row
- 12-08 12:05 settle by ly:AUTONOMY: mailed ly:orch the triage item with its orch instruction, because the orch verdict of the item's row
- 12-08 11:53 settle by ly:AUTONOMY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's row
- 12-08 11:30 board-write by operator: changed T8 finalize-gate-scales-with-change: depends_on; removed T7 landing-batch-late-arrival
- 12-08 11:27 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `lym-calls-tenter`; notes waiting: `empty-diff-run-l-followup-a6354f`, `dobby-cpu-cost`; notes gone: none, because E2 waits on tenter's version tag from another hub, so it is skipped. E4 (darn) and E3 (dobby) each stand alone in their group and neither is due, so both wait for a later line.
- 12-08 11:27 settle by ly:AUTONOMY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's row
- 12-08 11:01 settle by ly:AUTONOMY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's row
- 12-08 10:45 board-write by operator: changed E2 lym-calls-tenter: depends_on; removed T10 area-to-tenter
- 12-08 10:39 board-write by operator: removed T4 empty-diff-run-loses-report; removed T1 drift-judge-guard-attribution
- 12-08 10:27 settle by ly:AUTONOMY: mailed ly:orch the triage item with its orch instruction, because the orch verdict of the item's row
- 12-08 10:27 settle by ly:AUTONOMY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's row
- 12-08 09:58 settle by ly:AUTONOMY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's row
- 12-08 09:32 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `area-network-policy`; notes waiting: none; notes gone: none, because E1 area-network-policy waits on tenter's network policy, which the tenter hub builds, and on area-to-tenter, and its scope spans several modules, so I set triage_skip on it rather than make a task.
- 12-08 09:31 settle by ly:AUTONOMY: mailed ly:orch the intake item with its info instruction, because the info verdict of the item's row
- 12-08 09:28 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: none; notes waiting: `research-strand-no-source`; notes gone: none, because E1 research-strand-no-source is a lone new note, not due, so it forms no group and waits for a later line; it also carries depends_on area-to-tenter and needs a Discussion before any code, which a later line should weigh.
- 12-08 09:27 settle by ly:AUTONOMY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's row
- 12-08 08:27 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: none; notes waiting: `area-grants-inside-writable`; notes gone: none, because B1 is the only note in the line, so it forms a group of one; it is marked new, not due, so it waits for a later line instead of becoming a task.
- 12-08 08:26 settle by ly:AUTONOMY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's row
- 12-08 07:27 settle by ly:AUTONOMY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's row
- 12-07 20:42 board-write by operator: changed T2 gate-budget-host-load: depends_on; removed T1 test-dash-core-dumps
- 12-07 20:28 settle by ly:AUTONOMY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's row
- 12-07 20:25 settle by ly:AUTONOMY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's row
- 12-07 20:14 board-write by operator: changed T1 test-dash-core-dumps: depends_on; changed T2 gate-budget-host-load: depends_on; removed T17 quarry-typescript-alphabet
- 12-07 20:04 board-write by operator: removed T4 nudge-reply-read-followup-5daf36; removed T3 claude-statusline-cost
- 12-07 19:47 board-write by operator: changed T17 quarry-typescript-alphabet: depends_on; changed T1 test-dash-core-dumps: depends_on; changed T2 gate-budget-host-load: depends_on; removed T16 typescript-red-first-docs
- 12-07 19:27 settle by ly:triage: the triage agent settled its line: tasks made: `claude-statusline-cost` (`claude-statusline-cost`, `reed-status-bar-followup-1469d0`); notes skipped: `reed-status-bar-followup-458f2e`, `farm-uv-go-tiers-followup-1e9e5f`; notes waiting: `nudge-reply-read-followup-5daf36`, `burler-fix-gate-halt-reason`, `shellguard-interpreter-edit`; notes gone: none, because E2 and E4 ask for the same change to the Claude Code status line command, so I merged them into one draft darn task with profile solid. E5 and E6 need the operator's own hands on the hub, so they are skipped. E1, B2 and B1 each stand alone in their package and none is due, so they wait for a later line.
- 12-07 19:26 settle by ly:AUTONOMY: mailed ly:orch the intake item with its info instruction, because the info verdict of the item's row
- 12-07 19:25 settle by ly:AUTONOMY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's row
- 12-07 19:25 settle by ly:AUTONOMY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's row
- 12-07 19:23 board-write by operator: changed T1 test-dash-core-dumps: depends_on; changed T2 gate-budget-host-load: depends_on; removed T4 farm-uv-go-tiers
- 12-07 19:18 board-write by operator: changed R3 reed-bar-load-after: depends_on; removed T5 reed-status-bar-cost
- 12-07 19:04 board-write by operator: changed T16 typescript-red-first-docs: depends_on; changed T17 quarry-typescript-alphabet: depends_on; changed T1 test-dash-core-dumps: depends_on; changed T2 gate-budget-host-load: depends_on; removed T15 npm-lock-dependency-kind
- 12-07 18:48 settle by ly:AUTONOMY: dropped ly:orch's reply #6745, because its forward has no entry in the relay record
- 12-07 18:42 settle by ly:AUTONOMY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's row
- 12-07 18:39 board-write by operator: changed T1 test-dash-core-dumps: depends_on; changed T4 farm-uv-go-tiers: depends_on; changed T2 gate-budget-host-load: depends_on; removed T12 farm-pair-venv-warning
- 12-07 18:37 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `reed-bar-load-after`; notes waiting: none; notes gone: none, because R3 reed-bar-load-after is a live load measurement on Neve, not a code change, and it waits on reed-status-bar-cost landing, the operator installing that lym and a load of about eight runs, so it got a triage_skip instead of a task.
- 12-07 18:29 board-write by operator: changed T1 test-dash-core-dumps: depends_on; changed T2 gate-budget-host-load: depends_on; removed T8 redfirst-dotnet-clr-crash
- 12-07 18:27 settle by ly:triage: the triage agent settled its line: tasks made: `gate-budget-host-load` (`redfirst-dotnet-followup-6eba2d`, `gate-budget-host-load`, `farm-gate-capability-skips`); notes skipped: none; notes waiting: `nudge-reply-read-followup-5daf36`, `burler-fix-gate-halt-reason`; notes gone: none, because B1, B3 and E2 all change lym gate test in internal/gatecli, so I merged them into one draft darn task, solid, kept as B1's slug (now T2). E1 (dobby) and B2 (shed/burler) each stand alone in their package and are not due, so they wait for a later line. The merged task records issues 421 and 423 only; B3's issue 420 was not carried over, though the board says a merge carries it, so the orch may want to add it.
- 12-07 18:26 settle by ly:AUTONOMY: mailed ly:orch the intake item with its info instruction, because the info verdict of the item's row
- 12-07 18:25 settle by ly:AUTONOMY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's row
- 12-07 18:08 settle by ly:AUTONOMY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's row
- 12-07 18:08 settle by ly:AUTONOMY: dropped ly:npm-lock-dependency-kind:darn's reply #6731, because its forward has no entry in the relay record
- 12-07 18:06 board-write by operator: changed T15 npm-lock-dependency-kind: depends_on; changed T16 typescript-red-first-docs: depends_on; changed T17 quarry-typescript-alphabet: depends_on; changed T1 test-dash-core-dumps: depends_on; removed T14 typescript-scope-row
- 12-07 17:51 board-write by operator: changed T13 autonomy-mail-noise: depends_on; changed T1 test-dash-core-dumps: depends_on; removed T3 pyt-septim-farm-trial; removed T7 nudge-reply-read-by-lym
- 12-07 17:40 board-write by operator: changed R2 area-trial-lyt: depends_on; changed T11 area-claude-state-home: depends_on; removed T2 area-shell-bashrc
- 12-07 17:26 settle by ly:triage: the triage agent settled its line: tasks made: `test-dash-core-dumps` (`test-dash-core-dumps`, `gate-report-test-counts`); notes skipped: `area-to-tenter`; notes waiting: `nudge-reply-read-followup-5daf36`; notes gone: none, because The two gate notes became one draft darn task, profile solid; area-to-tenter waits on tenter outside this hub, so it got triage_skip; nudge-reply-read-followup-5daf36 is a lone new dobby note and waits for a later line.
- 12-07 17:25 settle by ly:AUTONOMY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's row
- 12-07 17:11 board-write by operator: removed T1 reed-typing-lag; removed T6 raddle-parent-approval
- 12-07 16:53 board-write by operator: changed T12 farm-pair-venv-warning: depends_on; removed T4 farm-pair-per-host
- 12-07 16:25 settle by ly:AUTONOMY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's row
- 12-07 16:25 settle by ly:AUTONOMY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's row
- 12-07 16:23 board-write by operator: changed T15 npm-lock-dependency-kind: depends_on; removed T5 import-closure-n-followup-2745ef
- 12-07 16:16 board-write by operator: changed R1 codex-web-hook-probe: depends_on; changed R2 area-trial-lyt: depends_on; removed T9 area-claude-login-print
- 12-07 15:46 board-write by operator: changed T14 typescript-scope-row: depends_on; changed T15 npm-lock-dependency-kind: depends_on; changed T16 typescript-red-first-docs: depends_on; changed T17 quarry-typescript-alphabet: depends_on; removed T13 import-closure-node-dist
- 12-07 15:30 settle by ly:AUTONOMY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's row
- 12-07 14:00 settle by ly:AUTONOMY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's row
- 12-07 13:55 board-write by operator: changed T13 import-closure-node-dist: depends_on; changed T14 typescript-scope-row: depends_on; changed T15 npm-lock-dependency-kind: depends_on; changed T16 typescript-red-first-docs: depends_on; changed T17 quarry-typescript-alphabet: depends_on; removed T1 counter-kind-registry

