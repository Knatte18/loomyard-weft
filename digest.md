# Hub digest

The important events of the 24 hours up to 2026-12-20T09:27:33Z UTC, newest first, grouped by entry.
It is rendered from `_lym/events/hub-events.jsonl` on every change of the record and is overwritten.

## farm-ram-root-from-memory

- 12-20 09:27 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-20 08:40 run-start by ly:DOBBY: started the run's first pass
- 12-19 20:46 board-write by ly:orch: changed T38 farm-ram-root-from-memory: released, because Farm RAM caps every gate run
- 12-19 20:46 board-write by ly:orch: changed T38 farm-ram-root-from-memory: released, status draft → none, because Farm RAM is the bottleneck of the test-cut wave
- 12-19 20:46 board-write by ly:orch: changed T38 farm-ram-root-from-memory: depends_on, because Both touch lymnet/farmserve
- 12-19 20:46 board-write by ly:orch: created T38 farm-ram-root-from-memory (task), because Operator: septim has 64 GB RAM with much to spare; the RAM root floor holds the farm

## dobby-pass-wave-c21aa2-decisions

- 12-20 09:22 settle by ly:RELAY: relayed ly:orch's answer to question #10540 to ly:dobby-pass-wave-c21aa2-decisions:darn, because the orch answered the forward of the question
- 12-20 09:21 settle by ly:orch: decision add: Measure: cite the study as before, no live sample, no after call, because The installed lym runs the old code, so no after figure can be taken inside the run, and a live ps loop on Neve reads a dobby driving other runs without adding to the study's figure.
- 12-20 09:21 settle by ly:RELAY: handed question #10540 on to ly:orch, because the answerer escalated: The records do not settle this, so it falls under "a design choice the record leaves open" and "a view across runs". The entry's Wanted says "Measure the dobby's direct child starts per hour before and after on a hub driving several runs, and state both in the change description", and the decision record's Goal repeats it, with empty Decisions and Acceptance criteria and no "Added after Discussion" entry. Nothing says whether the after figure may be left for after deploy, which would leave that line partly unmet, or whether a board note should carry it (a board write is the orch's call). The new before sample in (2) reads the live prime dobby on Neve while it drives other runs, and the record names no such sample or its limits. For (1): the report the entry cites gives the before figure ("Direct children of the dobby | 231 | 269" over 3,087 s; "161 per hour are `lym loom pusher` processes"), and it looks sufficient without (2). The orch still has to decide (2) and (3).
- 12-20 09:21 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-20 09:21 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-20 09:21 settle by ly:RELAY: batched the held-turn notice #10541 of ly:dobby-pass-wave-c21aa2-decisions:darn, because an answerer works on its question #10540
- 12-20 09:21 settle by ly:RELAY: started an answerer for question #10540 from ly:dobby-pass-wave-c21aa2-decisions:darn, because an answerer reads the run's records before its question reaches the orch
- 12-20 09:08 run-start by ly:DOBBY: started the run's first pass
- 12-20 09:08 board-write by ly:orch: changed T12 dobby-pass-wave-c21aa2-decisions: released, status draft → none, because Full auto: release the task settled from the operator's question on F1 and F2.
- 12-20 09:08 board-write by ly:orch: changed T12 dobby-pass-wave-c21aa2-decisions: body, recipe none → darn, title, touches, because F1 settled: fold the pusher starts into the dobby; skip the CPU profiling, whose gain is small.
- 12-20 09:08 board-write by ly:orch: changed T12 dobby-pass-wave-c21aa2-decisions: handle F1 → T12, kind note → task, status none → draft, because Operator asked after F1; a note is planned or deleted, and the pusher fold cuts lym process starts as the operator wants.

## T19 beam-ready-auto-finalize

- 12-20 09:08 board-write by ly:orch: changed T19 beam-ready-auto-finalize: released, status draft → none, because Full auto: release the task settled from the operator's question on F1 and F2.
- 12-20 09:08 board-write by ly:orch: changed T19 beam-ready-auto-finalize: recipe none → darn, touches, because Give the task its paths so overlap checks judge it by them.
- 12-20 09:08 board-write by ly:orch: changed T19 beam-ready-auto-finalize: depends_on, handle F2 → T19, kind note → task, status none → draft, because F2 comes from the same issue #528 as beam-ready-own-squash-merge and changes the same beamcli code, so it follows it.

## T4 driftcli-repeats-engine-cases

- 12-20 09:08 board-write by operator: removed T4 driftcli-repeats-engine-cases
- 12-20 08:40 run-start by ly:DOBBY: started the run's first pass
- 12-19 17:30 board-write by ly:orch: changed T4 driftcli-repeats-engine-cases: released, status draft → none
- 12-19 17:30 board-write by ly:orch: changed T4 driftcli-repeats-engine-cases: depends_on
- 12-19 17:20 board-write by ly:triage: changed T4 driftcli-repeats-engine-cases: body, handle E4 → T4, kind note → task, labels, profile none → light, recipe none → darn, status none → draft, touches, because triage of note E4: an enhancement note alone in its group becomes a darn task of profile light (lym board entry-types)

## T9 farm-skew-refusal-way-forward

- 12-20 09:07 board-write by ly:orch: changed T9 farm-skew-refusal-way-forward: body, because Triage flagged that the note asks for a local fallback; the operator rules every gate run onto the farm, so the task waits for the release instead.
- 12-20 09:06 board-write by ly:triage: changed T9 farm-skew-refusal-way-forward: released, status draft → none, because triage: release of the darn task made from note farm-skew-refusal-way-forward
- 12-20 09:06 board-write by ly:triage: changed T9 farm-skew-refusal-way-forward: depends_on, because triage: the waits the line names for farm-skew-refusal-way-forward, less the one on a note that became no task
- 12-20 09:05 board-write by ly:triage: changed T9 farm-skew-refusal-way-forward: handle B3 → T9, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because triage of note farm-skew-refusal-way-forward: a bug note with several faults becomes a solid darn task

## T2 farm-vet-truncated-cgo-file

- 12-20 09:07 board-write by ly:orch: changed T2 farm-vet-truncated-cgo-file: body, issues; merged B2 farm-vet-empty-cgo-tier1 into farm-vet-truncated-cgo-file, because Triage escalation option 1: issue #524 is the same empty cgo file fault in tier1, so it folds into the task that already owns it.
- 12-20 07:49 board-write by ly:triage: changed T2 farm-vet-truncated-cgo-file: released, status draft → none, because triage agent: release the darn bug task made from its note, waits set
- 12-20 07:49 board-write by ly:triage: changed T2 farm-vet-truncated-cgo-file: touches, because triage agent: narrow touches to where the farm run result is judged, so it does not overlap report.go and ratchet.go
- 12-20 07:48 board-write by ly:triage: changed T2 farm-vet-truncated-cgo-file: depends_on, because triage agent: the line names the first two waits; the board notice asks to chain after finalize-unrun-gate-escalation on internal/gatecli
- 12-20 07:48 board-write by ly:triage: changed T2 farm-vet-truncated-cgo-file: depends_on, because triage agent: the triage line names both waits; both tasks touch lymnet/farmserve
- 12-20 07:48 board-write by ly:triage: changed T2 farm-vet-truncated-cgo-file: handle B1 → T2, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because triage agent: lone bug note farm-vet-truncated-cgo-file becomes a darn task by the board entry-types bug rule; solid because a trim racing a running build is a data risk
- 12-20 07:48 board-write by ly:orch: created B1 farm-vet-truncated-cgo-file (note), because A farm build fault cost a run its one measurement call; it is a lym bug and goes on the board

## T10 heddle-launch-lacks-file-entries

- 12-20 09:06 board-write by ly:triage: changed T10 heddle-launch-lacks-file-entries: released, status draft → none, because triage: release of the darn task made from note heddle-launch-lacks-file-entries
- 12-20 09:06 board-write by ly:triage: changed T10 heddle-launch-lacks-file-entries: depends_on, because triage: the wait the line names for heddle-launch-lacks-file-entries
- 12-20 09:06 board-write by ly:triage: changed T10 heddle-launch-lacks-file-entries: handle B4 → T10, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because triage of note heddle-launch-lacks-file-entries: a lone bug note becomes a light darn task

## move-declaration-verb

- 12-20 09:06 run-start by ly:DOBBY: started the run's first pass
- 12-20 09:06 board-write by ly:triage: changed T8 move-declaration-verb: released, status draft → none, because triage: release of the darn task made from note move-declaration-verb
- 12-20 09:05 board-write by ly:triage: changed T8 move-declaration-verb: handle E3 → T8, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because triage of note move-declaration-verb: a lone enhancement note becomes a light darn task

## T6 beam-ready-own-squash-merge

- 12-20 09:06 board-write by ly:triage: changed T6 beam-ready-own-squash-merge: released, status draft → none, because triage: release of the darn task made from note beam-ready-own-squash-merge
- 12-20 09:06 board-write by ly:triage: changed T6 beam-ready-own-squash-merge: depends_on, because triage: the waits the line names for beam-ready-own-squash-merge
- 12-20 09:05 board-write by ly:triage: changed T6 beam-ready-own-squash-merge: body, handle B1 → T6, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because triage of note beam-ready-own-squash-merge: a lone bug note becomes a darn task, solid for the landing data risk

## T37 test-fold-configcli

- 12-20 09:02 board-write by operator: removed T37 test-fold-configcli
- 12-20 08:39 settle by ly:RELAY: relayed the answerer's answer to question #10524 to ly:test-fold-configcli:darn, because the answerer answered within the run's records
- 12-20 08:39 settle by ly:RELAY: started an answerer for question #10524 from ly:test-fold-configcli:darn, because an answerer reads the run's records before its question reaches the orch
- 12-20 08:35 run-start by ly:DOBBY: started the run's first pass
- 12-19 21:02 board-write by ly:orch: changed T37 test-fold-configcli: body, because Name the measure calls so no run asks for them
- 12-19 20:28 board-write by ly:orch: changed T37 test-fold-configcli: released, status draft → none, because Second test-cut wave after the ideengine pilot cut 44 percent
- 12-19 20:27 board-write by ly:orch: created T37 test-fold-configcli (task), because The ideengine pilot cut processes and git calls by 44 percent; the wave goes on down the cost ranking as darn tasks

## T1 landing-batch-ke-followup-377eee

- 12-20 08:57 board-write by ly:triage: changed T1 landing-batch-ke-followup-377eee: released, status draft → none, because release of the task triage made from note landing-batch-ke-followup-377eee, its waits set
- 12-20 08:57 board-write by ly:triage: changed T1 landing-batch-ke-followup-377eee: depends_on, because waits the triage line names for note landing-batch-ke-followup-377eee
- 12-20 08:57 board-write by ly:triage: changed T1 landing-batch-ke-followup-377eee: body, handle E3 → T1, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because triage of note landing-batch-ke-followup-377eee: a lone note of type enhancement becomes a darn task, solid because it changes how landings reach the parent branch
- 12-20 08:56 board-write by operator: created E3 landing-batch-ke-followup-377eee (note)

## landing-batch-keeps-place

- 12-20 08:56 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-20 08:56 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-20 08:56 settle by arbiter: circling continue: Code-Bouncer round 1, because Arbiter ruling on F5: the three remaining solo landings (a landing that takes or drops a pull request, a fixer change not judged at the task head, a failed queue read in othersQueued) are accepted as exceptions to Goal point 2; the fixer names them in the change description. F1-F3 are verified closed; round 2 also reviews round 1's fixes, as the judge's CONTINUE verdict asked.
- 12-20 07:12 run-start by ly:DOBBY: started the run's first pass
- 12-20 07:10 board-write by ly:orch: changed T11 landing-batch-keeps-place: run_settings, because Operator asked for a notice when it lands
- 12-20 07:07 board-write by ly:orch: changed T11 landing-batch-keeps-place: depends_on, because Operator said fix it now; the triage chain put it behind seven tasks, so it runs first and rebases over them
- 12-19 21:29 board-write by ly:orch: changed T11 landing-batch-keeps-place: released, because Operator: fix it now
- 12-19 21:29 board-write by ly:orch: changed T11 landing-batch-keeps-place: released, status draft → none, because Operator: fix it now
- 12-19 21:29 board-write by ly:triage: changed T11 landing-batch-keeps-place: depends_on, because triage of landing-batch-keeps-place: the note waits, plus the chain the board notice asks for with merge-in-landing-old-commit on internal/landingshed
- 12-19 21:29 board-write by ly:triage: changed T11 landing-batch-keeps-place: depends_on, because triage of landing-batch-keeps-place: keeps every wait its note depends_on names
- 12-19 21:29 board-write by ly:triage: changed T11 landing-batch-keeps-place: handle B1 → T11, kind note → task, labels, profile none → solid, recipe none → darn, status none → draft, touches, because triage of the lone note landing-batch-keeps-place: a bug becomes a darn task, solid because it changes how landing runs queue and gate
- 12-19 21:28 board-write by ly:orch: created B1 landing-batch-keeps-place (note), because Operator: a run in Finalize must hold a lock so it never rebases and reruns its landing gate

## test-fold-preflightshed

- 12-20 08:55 settle by ly:RELAY: relayed the answerer's answer to question #10534 to ly:test-fold-preflightshed:describe, because the answerer answered within the run's records
- 12-20 08:54 settle by ly:RELAY: started an answerer for question #10534 from ly:test-fold-preflightshed:describe, because an answerer reads the run's records before its question reaches the orch
- 12-20 08:30 settle by ly:RELAY: relayed the answerer's answer to question #10518 to ly:test-fold-preflightshed:darn, because the answerer answered within the run's records
- 12-20 08:30 settle by ly:RELAY: started an answerer for question #10518 from ly:test-fold-preflightshed:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 21:02 board-write by ly:orch: changed T36 test-fold-preflightshed: body, because Name the measure calls so no run asks for them
- 12-19 20:28 board-write by ly:orch: changed T36 test-fold-preflightshed: released, status draft → none, because Second test-cut wave after the ideengine pilot cut 44 percent
- 12-19 20:27 board-write by ly:orch: created T36 test-fold-preflightshed (task), because The ideengine pilot cut processes and git calls by 44 percent; the wave goes on down the cost ranking as darn tasks

## T33 test-fold-tenting

- 12-20 08:54 board-write by operator: removed T33 test-fold-tenting
- 12-20 08:11 settle by ly:RELAY: relayed the answerer's answer to question #10502 to ly:test-fold-tenting:darn, because the answerer answered within the run's records
- 12-20 08:11 settle by ly:RELAY: started an answerer for question #10502 from ly:test-fold-tenting:darn, because an answerer reads the run's records before its question reaches the orch
- 12-20 08:06 run-start by ly:DOBBY: started the run's first pass
- 12-19 21:02 board-write by ly:orch: changed T33 test-fold-tenting: body, because Name the measure calls so no run asks for them
- 12-19 20:28 board-write by ly:orch: changed T33 test-fold-tenting: released, status draft → none, because Second test-cut wave after the ideengine pilot cut 44 percent
- 12-19 20:26 board-write by ly:orch: created T33 test-fold-tenting (task), because The ideengine pilot cut processes and git calls by 44 percent; the wave goes on down the cost ranking as darn tasks

## T35 test-fold-heddlecli

- 12-20 08:54 board-write by operator: removed T35 test-fold-heddlecli
- 12-20 08:26 settle by ly:RELAY: relayed ly:orch's answer to question #10508 to ly:test-fold-heddlecli:darn, because the orch answered the forward of the question
- 12-20 08:26 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-20 08:26 settle by ly:RELAY: handed question #10508 on to ly:orch, because the answerer escalated: The question asks for a second farm call, past the limit the record states, so granting it is not the answerer's to do. The Measure section of the board entry and of the decision record says "after is one call, `lym gate test --tier tier2 --host farm <package>`, on the branch tip." The asker reports that call ran with one step failed and stopped before its last two steps, so its 156 is not a clean after figure. `lym gate timed-host-rule` says a repeat counts among the allowed calls, and one that would pass the limit is reported to the parent. For the orch's decision: the tip is now 6d32c9e82, a change to internal/heddlecli/cli_integration_test.go only, and one more `lym gate test --tier tier2 --host farm ./internal/heddlecli` there would give the after figure on the branch tip that the record asks for. The answerer recommends allowing it.
- 12-20 08:26 settle by ly:orch: decision add: One more after call on the fixed tip, because The earlier after call stopped on a failing step before its last two steps, so its figure is not a clean measure of the branch tip the record names.
- 12-20 08:25 settle by ly:RELAY: started an answerer for question #10508 from ly:test-fold-heddlecli:darn, because an answerer reads the run's records before its question reaches the orch
- 12-20 08:25 settle by ly:RELAY: relayed the answerer's answer to question #10506 to ly:test-fold-heddlecli:darn, because the answerer answered within the run's records
- 12-20 08:24 settle by ly:RELAY: started an answerer for question #10506 from ly:test-fold-heddlecli:darn, because an answerer reads the run's records before its question reaches the orch
- 12-20 08:17 run-start by ly:DOBBY: started the run's first pass
- 12-19 21:02 board-write by ly:orch: changed T35 test-fold-heddlecli: body, because Name the measure calls so no run asks for them
- 12-19 20:28 board-write by ly:orch: changed T35 test-fold-heddlecli: released, status draft → none, because Second test-cut wave after the ideengine pilot cut 44 percent
- 12-19 20:27 board-write by ly:orch: created T35 test-fold-heddlecli (task), because The ideengine pilot cut processes and git calls by 44 percent; the wave goes on down the cost ranking as darn tasks

## beam-orch-strand-unlisted-name

- 12-20 08:50 run-start by ly:DOBBY: started the run's first pass
- 12-19 21:09 board-write by ly:triage: changed T13 beam-orch-strand-unlisted-name: released, status draft → none, because Release of the task made from note B1 under the triage agent release write: no feature label and no operator hold.
- 12-19 21:09 board-write by ly:triage: changed T13 beam-orch-strand-unlisted-name: depends_on, because The triage line makes note B1 wait on test-cut-cli-misc, which also changes internal/orchcli.
- 12-19 21:09 board-write by ly:triage: changed T13 beam-orch-strand-unlisted-name: handle B1 → T13, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because Triage of note B1 (beam-orch-strand-unlisted-name): a bug note becomes a darn task of profile light under lym board entry-types.
- 12-19 21:08 board-write by ly:orch: created B1 beam-orch-strand-unlisted-name (note), because Weaver of test-cut-cli-misc found a naming mismatch between orchStrandFullName and OrchStrandOf; code checked

## test-cut-loom-plan

- 12-20 08:42 settle by ly:RELAY: relayed ly:orch's answer to question #10526 to ly:test-cut-loom-plan:weaver, because the orch answered the forward of the question
- 12-20 08:42 board-write by operator: replaced the decision record of T17 test-cut-loom-plan
- 12-20 08:42 settle by ly:orch: decision add: Test-cut ledger: figures and removed tests, because Card 33 asks for the ledger in the record, since the Describe session reads the record; the lists pass the size one decision notice may carry, so the record names their file.
- 12-20 08:41 settle by ly:RELAY: batched the held-turn notice #10527 of ly:test-cut-loom-plan:weaver, because an answerer works on its question #10526
- 12-20 08:41 settle by ly:RELAY: started an answerer for question #10526 from ly:test-cut-loom-plan:weaver, because an answerer reads the run's records before its question reaches the orch
- 12-19 20:06 settle by ly:RELAY: batched the held-turn notice #10339 of ly:test-cut-loom-plan:weaver, because its last question was answered at 2026-12-19T20:06:52Z and it has posted nothing since
- 12-19 20:06 settle by ly:RELAY: relayed ly:orch's answer to question #10324 to ly:test-cut-loom-plan:weaver, because the orch answered the forward of the question
- 12-19 20:04 settle by ly:RELAY: handed question #10324 on to ly:orch, because the answerer escalated: The records do not answer this. The board entry of test-cut-loom-plan says only "Every gate passes" (Done when), and no line found in the decision record or plan names a host for an untimed card gate or covers a farm/hub build mismatch. It also needs a view beyond this run: the farm on septim runs lym build 3c205b29df1f, this hub runs eb04cb4e8217, and the asker reports no verified release on this machine, so fixing that is a peer or release step for the orch or operator. For the orch: `lym help gate test` lists `--host local` as a per-call override of beam.gate_host, which may let the card 18 gate (commit e67562a4b) run on this machine without the release step; `lym gate timed-host-rule` governs only timed calls whose times are compared, so it does not settle this. The weaver is waiting to hear when or how to rerun the gate.
- 12-19 20:04 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 20:04 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 20:04 settle by ly:RELAY: batched the held-turn notice #10325 of ly:test-cut-loom-plan:weaver, because an answerer works on its question #10324
- 12-19 20:03 settle by ly:RELAY: started an answerer for question #10324 from ly:test-cut-loom-plan:weaver, because an answerer reads the run's records before its question reaches the orch
- 12-19 18:32 settle by ly:orch: hold lift, because testtiming-redundancy-memory landed as dea5cc256; the redundancy measurement is bounded now
- 12-19 17:47 settle by ly:orch: hold: Waits for testtiming-redundancy-memory to land: its testtiming -redundancy calls hung Neve on 2026-12-19
- 12-19 17:46 settle by ly:orch: hold: Waits for testtiming-redundancy-memory: its loomcli redundancy run hung Neve on 2026-12-19
- 12-19 17:46 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 17:40 settle by piecer: the piecer settled the run-notice driver-dead|running|1797693291321780309 with respawn, because The notice said run test-cut-loom-plan was running at Weave with its driver strand dead. Status showed state running at Weave, step 17 of 23, with the driver dead. I ran `lym loom start`, which reported ok with the driver go. The last step's trace id and revision then changed, so a new step attempt began, but progress stayed at Weave step 17, so the run has not visibly advanced yet. Settled on respawn; if Weave does not progress, the next look should check the driver again.
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 15:18 board-write by operator: replaced the decision record of T17 test-cut-loom-plan
- 12-19 15:18 settle by ly:orch: decision add: The redundancy report runs per task with tier tags into its own scratch file, because With integration,tmux tierSelection judges tier0 alone, so every tier1 test lands in no coverage; tier tags are refused by the committed report's tags header, and ten concurrent test-cut runs splicing docs/benchmarks/test-redundancy.md would conflict at landing.
- 12-19 15:14 board-write by operator: changed T17 test-cut-loom-plan: discussed, record_body_sha256
- 12-19 15:14 settle by arbiter: driver restep at awaiting of Discussion-Bouncer: arbiter resume
- 12-19 15:14 settle by arbiter: driver spawn at awaiting of Discussion-Bouncer: arbiter spawned, to attempt-1
- 12-19 15:14 settle by arbiter: circling accept: Discussion-Bouncer round 2
- 12-19 15:14 settle by arbiter: decision add: The redundancy report runs over tier0 and tier1, is evidence checked by hand, and the plan's other cards are named, because Answers review finding F11 (parent-entry-redundancy-report-tags-proof-and-cards) from the record itself: the tag fact is the code's, the evidence rule is D5's and PATTERN-test-speed's, and the card order is the Notes'. It keeps the core of the added entry, which is report-driven deletion with one card per package. D5's evidence line stays true as written. The support log's rejected alternative concerns the stale lists of docs/benchmarks/test-redundancy.md used without a hand check, which this entry does not do.
- 12-19 14:58 settle by ly:orch: decision add: Deletion goes by the redundancy report, one card per package, because The operator's call (2026-12-19): deleting tests is mechanical once a tool names the redundant ones, and per-test cards spend planner quota on work that needs no design.
- 12-19 14:33 run-start by ly:DOBBY: started the run's first pass
- 12-19 14:22 board-write by ly:orch: changed T17 test-cut-loom-plan: profile none → light
- 12-19 14:21 board-write by ly:orch: changed T17 test-cut-loom-plan: released, status draft → none, because Operator's go-ahead 2026-12-19: ten parallel tapestry test cuts.
- 12-19 14:21 board-write by ly:orch: changed T17 test-cut-loom-plan: depends_on
- 12-19 14:21 board-write by ly:orch: created T17 test-cut-loom-plan (task)

## farm-gate-drops-update-files

- 12-20 08:36 run-start by ly:DOBBY: started the run's first pass
- 12-19 21:00 board-write by ly:orch: changed T21 farm-gate-drops-update-files: depends_on, because Both touch gatecli farm routing; T1 now goes first
- 12-19 18:51 board-write by ly:orch: changed T21 farm-gate-drops-update-files: body, issues; merged B2 farm-update-copy-back into farm-gate-drops-update-files, because Triage option 1: #513 duplicates #512; widen to every write in the tree, copied back from the farm
- 12-19 14:50 board-write by ly:triage: changed T21 farm-gate-drops-update-files: released, status draft → none, because note farm-gate-drops-update-files: darn task made from a bug note, no feature label and no operator hold
- 12-19 14:50 board-write by ly:triage: changed T21 farm-gate-drops-update-files: depends_on, because note farm-gate-drops-update-files: the waits its triage item names, plus the chain the notice asks for on test-cut-gate-report
- 12-19 14:50 board-write by ly:triage: changed T21 farm-gate-drops-update-files: depends_on, because note farm-gate-drops-update-files: the waits its triage item names
- 12-19 14:50 board-write by ly:triage: changed T21 farm-gate-drops-update-files: handle B1 → T21, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because note farm-gate-drops-update-files: a bug note becomes a darn task, profile light for an ordinary change

## loop-exited-names-finished-step

- 12-20 08:36 run-start by ly:DOBBY: started the run's first pass
- 12-20 07:10 board-write by ly:triage: changed T7 loop-exited-names-finished-step: released, status draft → none, because triage of note loop-exited-names-finished-step: released by the triage agent's release write
- 12-20 07:10 board-write by ly:triage: changed T7 loop-exited-names-finished-step: depends_on, because triage of note loop-exited-names-finished-step: the wait its line item names
- 12-20 07:09 board-write by ly:triage: changed T7 loop-exited-names-finished-step: handle B1 → T7, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because triage of note loop-exited-names-finished-step: a lone bug note, darn light by board entry-types

## farm-refuses-during-deploy-gap

- 12-20 08:36 landing by ly:DOBBY: farm-refuses-during-deploy-gap: landed as 0d567261fb0a
- 12-20 07:09 board-write by ly:orch: changed T1 farm-refuses-during-deploy-gap: run_settings, because Operator asked for a notice when it lands
- 12-20 07:07 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 21:06 run-start by ly:DOBBY: started the run's first pass
- 12-19 21:00 board-write by ly:orch: changed T1 farm-refuses-during-deploy-gap: depends_on, because Operator: T1 goes first; the deploy gap stalls runs at every landing
- 12-19 20:56 board-write by ly:orch: changed T1 farm-refuses-during-deploy-gap: released, because The deploy gap stalls a run at every landing, Finalize included
- 12-19 20:17 board-write by ly:triage: changed T1 farm-refuses-during-deploy-gap: released, status draft → none, because Release of the darn task triage made from note B1: no feature label and no operator hold.
- 12-19 20:17 board-write by ly:triage: changed T1 farm-refuses-during-deploy-gap: depends_on, because The waits the triage line names for note B1: tasks overlapping it on the gate code or label.
- 12-19 20:17 board-write by ly:triage: changed T1 farm-refuses-during-deploy-gap: handle B1 → T1, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because Lone bug note B1 made a darn task by the board entry-types rule; profile solid because it changes how every farm-hosted gate call is placed.
- 12-19 20:16 board-write by ly:orch: created B1 farm-refuses-during-deploy-gap (note), because Runs stall at every landing; the weaver holds on a refused gate until the orch answers

## T32 test-fold-forkaudit

- 12-20 08:36 board-write by operator: removed T32 test-fold-forkaudit
- 12-20 08:24 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-20 08:24 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-20 08:24 settle by arbiter: circling accept: Code-Bouncer round 1
- 12-20 08:03 settle by ly:RELAY: relayed ly:orch's answer to question #10494 to ly:test-fold-forkaudit:darn, because the orch answered the forward of the question
- 12-20 08:02 settle by ly:orch: decision add: One more after call on the fixed tip, because The earlier after call failed on a test-count budget finding, and the tip has changed since, so its figure no longer measures the branch tip the record names.
- 12-20 08:02 settle by ly:RELAY: handed question #10494 on to ly:orch, because the answerer escalated: The question asks for a gate call beyond the limit the record states, so it widens the run's scope. The "Measure" text of the board entry and of the decision record (line 20) says "after is one call, `lym gate test --tier tier2 --host farm <package>`, on the branch tip", and the asker says its allowed calls are done. `lym gate timed-host-rule` says a repeat that would pass the limit "is reported to the parent instead". For the orch's decision: the asker reports the after figure (276 processes, 240 git calls, baseline 317 and 268) came from tip 4d6110a7e, in a call that failed on a test-count budget finding. The branch log shows e7f0057c3 on top of it, so that figure is not from the branch tip the record names. One more call, `lym gate test --tier tier2 --host farm ./tools/forkaudit`, would measure the current tip. `lym gate timed-host-rule` gives `--host farm` when a farm peer serves the package's language.
- 12-20 08:02 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-20 08:02 settle by ly:RELAY: started an answerer for question #10494 from ly:test-fold-forkaudit:darn, because an answerer reads the run's records before its question reaches the orch
- 12-20 07:58 settle by ly:RELAY: relayed the answerer's answer to question #10491 to ly:test-fold-forkaudit:darn, because the answerer answered within the run's records
- 12-20 07:58 settle by ly:RELAY: started an answerer for question #10491 from ly:test-fold-forkaudit:darn, because an answerer reads the run's records before its question reaches the orch
- 12-20 07:51 run-start by ly:DOBBY: started the run's first pass
- 12-19 21:02 board-write by ly:orch: changed T32 test-fold-forkaudit: body, because Name the measure calls so no run asks for them
- 12-19 20:27 board-write by ly:orch: changed T32 test-fold-forkaudit: released, status draft → none, because Second test-cut wave after the ideengine pilot cut 44 percent
- 12-19 20:26 board-write by ly:orch: created T32 test-fold-forkaudit (task), because The ideengine pilot cut processes and git calls by 44 percent; the wave goes on down the cost ranking as darn tasks

## preflight-untracked-dot-lym

- 12-20 08:36 run-start by ly:DOBBY: started the run's first pass
- 12-19 20:52 board-write by ly:triage: changed T40 preflight-untracked-dot-lym: released, status draft → none, because triage agent: release of the darn task made from note preflight-untracked-dot-lym
- 12-19 20:52 board-write by ly:triage: changed T40 preflight-untracked-dot-lym: handle B2 → T40, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because triage agent: note preflight-untracked-dot-lym alone; bug -> darn light, packages shared with no other listed note

## test-fold-verifytree

- 12-20 08:30 settle by ly:RELAY: relayed the answerer's answer to question #10519 to ly:test-fold-verifytree:darn, because the answerer answered within the run's records
- 12-20 08:30 settle by ly:RELAY: started an answerer for question #10519 from ly:test-fold-verifytree:darn, because an answerer reads the run's records before its question reaches the orch
- 12-20 08:26 run-start by ly:DOBBY: started the run's first pass
- 12-19 21:02 board-write by ly:orch: changed T34 test-fold-verifytree: body, because Name the measure calls so no run asks for them
- 12-19 20:28 board-write by ly:orch: changed T34 test-fold-verifytree: released, status draft → none, because Second test-cut wave after the ideengine pilot cut 44 percent
- 12-19 20:27 board-write by ly:orch: changed T34 test-fold-verifytree: depends_on, because Both touch internal/verifytree
- 12-19 20:27 board-write by ly:orch: created T34 test-fold-verifytree (task), because The ideengine pilot cut processes and git calls by 44 percent; the wave goes on down the cost ranking as darn tasks

## test-fold-preflight

- 12-20 08:27 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-20 08:27 settle by arbiter: circling accept: Code-Bouncer round 1, because Arbiter ruling on F1: accept the gap. The review traced every failure-row restore as complete and failing its step on any I/O error, and the Reconcile step ends by asserting the hub healthy; adding a check after each restore would cut the measured drop and need a second repeat of the farm call the decision record does not allow. No BLOCKING finding is open and the live gate is green; F2 is fixed in 6b86b37e2.
- 12-20 07:56 settle by ly:RELAY: relayed the answerer's answer to question #10483 to ly:test-fold-preflight:darn, because the answerer answered within the run's records
- 12-20 07:56 settle by ly:RELAY: recorded the answerer's decision "One repeat of the after measurement on the fixed branch tip" on question #10483 from ly:test-fold-preflight:darn, because the run's records settle the call, so lym recorded it and the orch reads it in the batched report; it rests on: Decision record, Goal, Measure: 'State the package's processes, git calls and top-level tests before and after in the change description.' and 'after is one call, `lym gate test --tier tier2 --host farm <package>`, on the branch tip. No base checkout and no call on this machine.' The board entry's body has the same Measure section. The `--host farm` value also matches `lym gate timed-host-rule`.
- 12-20 07:56 settle by ly:RELAY: batched the held-turn notice #10484 of ly:test-fold-preflight:darn, because an answerer works on its question #10483
- 12-20 07:55 settle by ly:RELAY: started an answerer for question #10483 from ly:test-fold-preflight:darn, because an answerer reads the run's records before its question reaches the orch
- 12-20 07:53 settle by ly:RELAY: relayed the answerer's answer to question #10480 to ly:test-fold-preflight:darn, because the answerer answered within the run's records
- 12-20 07:53 settle by ly:RELAY: batched the held-turn notice #10481 of ly:test-fold-preflight:darn, because an answerer works on its question #10480
- 12-20 07:53 settle by ly:RELAY: started an answerer for question #10480 from ly:test-fold-preflight:darn, because an answerer reads the run's records before its question reaches the orch
- 12-20 07:47 run-start by ly:DOBBY: started the run's first pass
- 12-19 21:02 board-write by ly:orch: changed T31 test-fold-preflight: body, because Name the measure calls so no run asks for them
- 12-19 20:27 board-write by ly:orch: changed T31 test-fold-preflight: released, status draft → none, because Second test-cut wave after the ideengine pilot cut 44 percent
- 12-19 20:26 board-write by ly:orch: created T31 test-fold-preflight (task), because The ideengine pilot cut processes and git calls by 44 percent; the wave goes on down the cost ranking as darn tasks

## test-fold-runpusher

- 12-20 08:27 settle by ly:RELAY: started an answerer for question #10516 from ly:test-fold-runpusher:describe, because an answerer reads the run's records before its question reaches the orch
- 12-20 07:38 settle by ly:RELAY: relayed the answerer's answer to question #10459 to ly:test-fold-runpusher:darn, because the answerer answered within the run's records
- 12-20 07:38 settle by ly:RELAY: started an answerer for question #10459 from ly:test-fold-runpusher:darn, because an answerer reads the run's records before its question reaches the orch
- 12-20 07:35 run-start by ly:DOBBY: started the run's first pass
- 12-19 21:01 board-write by ly:orch: changed T29 test-fold-runpusher: body, because Name the measure calls so no run asks for them
- 12-19 20:27 board-write by ly:orch: changed T29 test-fold-runpusher: released, status draft → none, because Second test-cut wave after the ideengine pilot cut 44 percent
- 12-19 20:26 board-write by ly:orch: created T29 test-fold-runpusher (task), because The ideengine pilot cut processes and git calls by 44 percent; the wave goes on down the cost ranking as darn tasks

## test-fold-shedcli

- 12-20 08:14 settle by ly:RELAY: relayed the answerer's answer to question #10504 to ly:test-fold-shedcli:describe, because the answerer answered within the run's records
- 12-20 08:14 settle by ly:RELAY: started an answerer for question #10504 from ly:test-fold-shedcli:describe, because an answerer reads the run's records before its question reaches the orch
- 12-20 07:51 settle by ly:RELAY: relayed ly:orch's answer to question #10475 to ly:test-fold-shedcli:darn, because the orch answered the forward of the question
- 12-20 07:50 settle by ly:orch: decision add: One more after call on the fixed tip, because The repeat ran on a tree with a fold fault, so its figures are not an after figure; one green call on the tip is what the Measure section asks for.
- 12-20 07:50 settle by ly:RELAY: handed question #10475 on to ly:orch, because the answerer escalated: The records do not grant a third after call, so allowing it would widen the run's measurement limit. The entry's Measure section says "after is one call, `lym gate test --tier tier2 --host farm <package>`, on the branch tip". The decision record's "Added after Discussion (parent, 2026-12-20)" entry allows that call to be repeated once, and names the unmeasured landing only for a repeat that fails the same way (a farm build fault). The asker reports a repeat that failed differently, on tests broken by the run's own step order and fixed at 95db7fb3e, a case the record leaves open. `lym gate timed-host-rule` says a call that would pass the run's limit "is reported to the parent instead". For the parent to decide: one more `lym gate test --tier tier2 --host farm ./internal/shedcli` on the fixed tip, as the after figure and the check that the fix holds, or landing with the after figures named unmeasured. The timed-host rule gives `--host farm` as the host value.
- 12-20 07:50 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-20 07:50 settle by ly:RELAY: started an answerer for question #10475 from ly:test-fold-shedcli:darn, because an answerer reads the run's records before its question reaches the orch
- 12-20 07:48 settle by ly:RELAY: relayed ly:orch's answer to question #10464 to ly:test-fold-shedcli:darn, because the orch answered the forward of the question
- 12-20 07:48 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-20 07:47 settle by ly:orch: decision add: Repeat the after measurement once after a farm build fault, because The failure is a truncated cgo file in a third-party package the diff never touches, a farm build-cache fault rather than a measurement; the Measure rule is about one figure, not one attempt at one.
- 12-20 07:47 settle by ly:RELAY: handed question #10464 on to ly:orch, because the answerer escalated: The records do not allow a second measurement call, and do not say whether the change may land without after figures. The entry's Measure section (decision-record.md line 20) allows that "after is one call" and bars any call on this machine, and the decision record adds no entry that changes this. The timed-host rule (`lym gate timed-host-rule`, --host farm) says a repeat counts among the allowed calls, and one that would pass the limit is reported to the parent instead. So a repeat would widen the run's scope, and landing with the after figures unmeasured would drop what line 20 requires. The choice is the parent's. The asker reports the one call ran on farm:septim and exited 1 with 0 test binaries started, on a vet failure of the cgo package github.com/tree-sitter/tree-sitter-typescript/bindings/go (log _bolt/.lym/gate/runs/20261220T074658Z-tier2-303682.log), so it produced no figures.
- 12-20 07:47 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-20 07:47 settle by ly:RELAY: started an answerer for question #10464 from ly:test-fold-shedcli:darn, because an answerer reads the run's records before its question reaches the orch
- 12-20 07:44 settle by ly:RELAY: relayed the answerer's answer to question #10461 to ly:test-fold-shedcli:darn, because the answerer answered within the run's records
- 12-20 07:44 settle by ly:RELAY: batched the held-turn notice #10462 of ly:test-fold-shedcli:darn, because an answerer works on its question #10461
- 12-20 07:43 settle by ly:RELAY: started an answerer for question #10461 from ly:test-fold-shedcli:darn, because an answerer reads the run's records before its question reaches the orch
- 12-20 07:39 run-start by ly:DOBBY: started the run's first pass
- 12-19 21:02 board-write by ly:orch: changed T30 test-fold-shedcli: body, because Name the measure calls so no run asks for them
- 12-19 20:27 board-write by ly:orch: changed T30 test-fold-shedcli: released, status draft → none, because Second test-cut wave after the ideengine pilot cut 44 percent
- 12-19 20:26 board-write by ly:orch: created T30 test-fold-shedcli (task), because The ideengine pilot cut processes and git calls by 44 percent; the wave goes on down the cost ranking as darn tasks

## test-cut-cli-misc

- 12-20 08:05 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-20 08:05 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-2
- 12-20 08:04 settle by arbiter: circling continue: Code-Bouncer round 1, because Arbiter ruling on F1: the record asks for the three checks back. The Goal keeps every rule tested in a row or flow, D5 deletes a narrow case only when a kept row or flow covers it and otherwise makes it a row of the kept test, and D4 turns a cited test's other decision cases into rows rather than dropping them. No kept test holds the runner init's orphan reaping, the no-go-on-PATH refusal, or the join refused while the server drains or ends. The next round's fixer restores them: orphan reaping as a TestRunnerMode subtest through the real mode, and the other two as tier0 rows of kept tests.
- 12-19 21:08 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 19:58 settle by ly:RELAY: relayed ly:orch's answer to question #10316 to ly:test-cut-cli-misc:weaver, because the orch answered the forward of the question
- 12-19 19:58 settle by ly:RELAY: handed question #10316 on to ly:orch, because the answerer escalated: The run's records do not answer the question. The board entry, the decision record and the plan lines searched say nothing about merging main into this branch. The request is for 'lym fabric merge-in main', which changes the run's worktree and brings in another branch's commits, so it needs a view across runs (and I only read). The record does say 'no cost baseline is raised' (decision record, Constraints, PATTERN-test-speed), which matches the weaver not planning a raise; it does not say how to get the newer baseline. What I checked: card 21 is at 39793105c, and 'git branch --contains 7fb00112a' lists main but not test-cut-cli-misc. 7fb00112a ("gitrepo: write a push's tracking ref and upstream in process") lowers the git processes a push starts. Its file list shows no cost-baseline file, so I did not verify the weaver's claim that it set the baseline, nor the gate figures. The question also reports that the farm on septim refuses this hub's lym build (farm 14571d84176c, hub 3c205b29df1f). No record covers that either. It concerns machine state across runs, and you may need to see to the farm build. For the orch to decide: merge main into the run's worktree (or have it done), or give the weaver another way past tier1's internal/orchcli cost baseline.
- 12-19 19:58 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 19:57 settle by ly:RELAY: started an answerer for question #10316 from ly:test-cut-cli-misc:weaver, because an answerer reads the run's records before its question reaches the orch
- 12-19 18:33 settle by ly:RELAY: relayed the answerer's answer to question #10277 to ly:test-cut-cli-misc:weaver, because the answerer answered within the run's records
- 12-19 18:33 settle by ly:RELAY: recorded the answerer's decision "No test seam for a granted or waited lease through farmserve's Run in tier0" on question #10277 from ly:test-cut-cli-misc:weaver, because the run's records settle the call, so lym recorded it and the orch reads it in the batched report; it rests on: Decision record, Scope: 'Production code of the six packages only where a rule moves into a pure function (D2), with no change of behaviour.' D5 'Deleted': 'the kept row or flow asserts the same outcome over a case that reaches the same branch; otherwise the case becomes a row of the kept test.' D4: the farmserve tier0 serve flow over a pipe dial covers admission, lease, refusal and update.
- 12-19 18:33 board-write by operator: replaced the decision record of T19 test-cut-cli-misc
- 12-19 18:33 settle by ly:RELAY: batched the held-turn notice #10278 of ly:test-cut-cli-misc:weaver, because an answerer works on its question #10277
- 12-19 18:33 settle by ly:RELAY: started an answerer for question #10277 from ly:test-cut-cli-misc:weaver, because an answerer reads the run's records before its question reaches the orch
- 12-19 18:32 settle by ly:orch: hold lift, because testtiming-redundancy-memory landed as dea5cc256; the redundancy measurement is bounded now
- 12-19 17:47 settle by ly:orch: hold: Waits for testtiming-redundancy-memory to land: its testtiming -redundancy calls hung Neve on 2026-12-19
- 12-19 17:47 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-notice item with its orch instruction, because the orch verdict of the item's kind
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 15:51 settle by ly:RELAY: relayed the answerer's answer to question #10138 to ly:test-cut-cli-misc:plan, because the answerer answered within the run's records
- 12-19 15:51 settle by ly:RELAY: recorded the answerer's decision "D2 moves no function for the configured-dir, parent-orch and root-hold families" on question #10138 from ly:test-cut-cli-misc:plan, because the run's records settle the call, so lym recorded it and the orch reads it in the batched report; it rests on: Decision record: D2's heading and first paragraph (a decision moves into a pure function, and a row never builds another module's output), D2's bound that a rule already pure does not move and only its tests fold, D5 'Deleted' (an assertion that re-checks a lower package's own answer goes; the package's decision over that answer stays tested), the Goal, and carry-over d2-lists-families-its-criterion-excludes.
- 12-19 15:51 board-write by operator: replaced the decision record of T19 test-cut-cli-misc
- 12-19 15:50 settle by ly:RELAY: started an answerer for question #10138 from ly:test-cut-cli-misc:plan, because an answerer reads the run's records before its question reaches the orch
- 12-19 15:18 board-write by operator: replaced the decision record of T19 test-cut-cli-misc
- 12-19 15:18 settle by ly:orch: decision add: The redundancy report runs per task with tier tags into its own scratch file, because With integration,tmux tierSelection judges tier0 alone, so every tier1 test lands in no coverage; tier tags are refused by the committed report's tags header, and ten concurrent test-cut runs splicing docs/benchmarks/test-redundancy.md would conflict at landing.
- 12-19 15:17 board-write by operator: changed T19 test-cut-cli-misc: discussed, record_body_sha256
- 12-19 15:17 settle by ly:RELAY: dropped the run-watch item of test-cut-cli-misc, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-19 15:17 settle by arbiter: driver restep at awaiting of Discussion-Bouncer: arbiter resume
- 12-19 15:17 settle by arbiter: driver spawn at awaiting of Discussion-Bouncer: arbiter spawned, to attempt-1
- 12-19 15:17 settle by arbiter: circling accept: Discussion-Bouncer round 2
- 12-19 15:17 settle by arbiter: decision add: The redundancy-report deletion runs per tier range, off the tracked report, and is proved by the before-cut list, because The parent's entry holds the operator's call to delete per package by the redundancy report. As written it cannot carry that out. -tags integration,tmux selects tier0 alone (cmd/testtiming/main.go tierSelection), so tier1 tests are never judged. -pkg resolves only in the module the command runs in, and lymnet is a separate module (lymnet/go.mod). -out defaults to docs/benchmarks/test-redundancy.md (cmd/testtiming/redundancy.go defaultRedundancyOut), which D8 keeps unchanged. The candidate list excludes only keep-marked tests, so it can name tests that D5 and D6 keep under their names. A report run after the cut has no row for a deleted test. This entry keeps the operator's per-package method and restores what D5, D6 and D8 already settle; tier1 holds no tmux server (pattern/PATTERN-test-speed.md), so the range asks for no tmux-tier run. It settles round-2 Discussion review finding F1.
- 12-19 14:58 settle by ly:orch: decision add: Deletion goes by the redundancy report, one card per package, because The operator's call (2026-12-19): deleting tests is mechanical once a tool names the redundant ones, and per-test cards spend planner quota on work that needs no design.
- 12-19 14:40 run-start by ly:DOBBY: started the run's first pass
- 12-19 14:22 board-write by ly:orch: changed T19 test-cut-cli-misc: profile none → light
- 12-19 14:21 board-write by ly:orch: changed T19 test-cut-cli-misc: released, status draft → none, because Operator's go-ahead 2026-12-19: ten parallel tapestry test cuts.
- 12-19 14:21 board-write by ly:orch: changed T19 test-cut-cli-misc: depends_on
- 12-19 14:21 board-write by ly:orch: created T19 test-cut-cli-misc (task)

## test-fold-hardencli

- 12-20 08:05 settle by ly:RELAY: relayed the answerer's answer to question #10500 to ly:test-fold-hardencli:describe, because the answerer answered within the run's records
- 12-20 08:04 settle by ly:RELAY: started an answerer for question #10500 from ly:test-fold-hardencli:describe, because an answerer reads the run's records before its question reaches the orch
- 12-20 07:35 settle by ly:RELAY: relayed the answerer's answer to question #10455 to ly:test-fold-hardencli:darn, because the answerer answered within the run's records
- 12-20 07:35 settle by ly:RELAY: started an answerer for question #10455 from ly:test-fold-hardencli:darn, because an answerer reads the run's records before its question reaches the orch
- 12-20 07:31 run-start by ly:DOBBY: started the run's first pass
- 12-19 21:01 board-write by ly:orch: changed T28 test-fold-hardencli: body, because Name the measure calls so no run asks for them
- 12-19 20:27 board-write by ly:orch: changed T28 test-fold-hardencli: released, status draft → none, because Second test-cut wave after the ideengine pilot cut 44 percent
- 12-19 20:26 board-write by ly:orch: created T28 test-fold-hardencli (task), because The ideengine pilot cut processes and git calls by 44 percent; the wave goes on down the cost ranking as darn tasks

## T24 test-fold-hubgeom

- 12-20 07:56 board-write by operator: removed T24 test-fold-hubgeom
- 12-20 07:49 settle by ly:RELAY: relayed the answerer's answer to question #10472 to ly:test-fold-hubgeom:describe, because the answerer answered within the run's records
- 12-20 07:48 settle by ly:RELAY: started an answerer for question #10472 from ly:test-fold-hubgeom:describe, because an answerer reads the run's records before its question reaches the orch
- 12-20 07:14 settle by ly:RELAY: relayed the answerer's answer to question #10436 to ly:test-fold-hubgeom:darn, because the answerer answered within the run's records
- 12-20 07:14 settle by ly:RELAY: started an answerer for question #10436 from ly:test-fold-hubgeom:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 21:41 run-start by ly:DOBBY: started the run's first pass
- 12-19 21:01 board-write by ly:orch: changed T24 test-fold-hubgeom: body, because Name the measure calls so no run asks for them
- 12-19 20:27 board-write by ly:orch: changed T24 test-fold-hubgeom: released, status draft → none, because Second test-cut wave after the ideengine pilot cut 44 percent
- 12-19 20:26 board-write by ly:orch: created T24 test-fold-hubgeom (task), because The ideengine pilot cut processes and git calls by 44 percent; the wave goes on down the cost ranking as darn tasks

## test-fold-heddleengine

- 12-20 07:36 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-20 07:34 settle by ly:RELAY: relayed the answerer's answer to question #10451 to ly:test-fold-heddleengine:darn, because the answerer answered within the run's records
- 12-20 07:34 settle by ly:RELAY: batched the held-turn notice #10453 of ly:test-fold-heddleengine:darn, because an answerer works on its question #10451
- 12-20 07:34 settle by ly:RELAY: started an answerer for question #10451 from ly:test-fold-heddleengine:darn, because an answerer reads the run's records before its question reaches the orch
- 12-20 07:28 run-start by ly:DOBBY: started the run's first pass
- 12-19 21:01 board-write by ly:orch: changed T27 test-fold-heddleengine: body, because Name the measure calls so no run asks for them
- 12-19 20:27 board-write by ly:orch: changed T27 test-fold-heddleengine: released, status draft → none, because Second test-cut wave after the ideengine pilot cut 44 percent
- 12-19 20:26 board-write by ly:orch: created T27 test-fold-heddleengine (task), because The ideengine pilot cut processes and git calls by 44 percent; the wave goes on down the cost ranking as darn tasks

## test-fold-tendercli

- 12-20 07:34 settle by ly:RELAY: relayed the answerer's answer to question #10450 to ly:test-fold-tendercli:darn, because the answerer answered within the run's records
- 12-20 07:34 settle by ly:RELAY: started an answerer for question #10450 from ly:test-fold-tendercli:darn, because an answerer reads the run's records before its question reaches the orch
- 12-20 07:28 run-start by ly:DOBBY: started the run's first pass
- 12-19 21:01 board-write by ly:orch: changed T26 test-fold-tendercli: body, because Name the measure calls so no run asks for them
- 12-19 20:27 board-write by ly:orch: changed T26 test-fold-tendercli: released, status draft → none, because Second test-cut wave after the ideengine pilot cut 44 percent
- 12-19 20:26 board-write by ly:orch: created T26 test-fold-tendercli (task), because The ideengine pilot cut processes and git calls by 44 percent; the wave goes on down the cost ranking as darn tasks

## test-cut-gate-report

- 12-20 07:32 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-20 07:32 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-3
- 12-20 07:16 settle by ly:RELAY: dropped the step of step-test-cut-gate-repo-f9c01ed5: its user note no longer stands, because the run moved on from where its agent asked for the operator's step
- 12-19 20:25 settle by ly:RELAY: relayed ly:orch's answer to question #10369 to ly:test-cut-gate-report:weaver, because the orch answered the forward of the question
- 12-19 20:24 settle by ly:RELAY: handed question #10369 on to ly:orch, because the answerer escalated: The weaver of run test-cut-gate-report reports that the farm on septim refuses this hub (farm build 5853f43432d0, hub build 301f399c17cb, no verified release on this machine) and that it is waiting for septim to take the hub. Card 9 is committed; card 10 is edited, uncommitted, and no test of it has run. Ending that wait needs a view across machines and runs, and possibly a step only the operator can take; neither the board entry nor the decision record says how to resolve it. The message names no command. For the parent's decision: docs/gate-farm.md lines 779-780 say a hub whose build differs from the farm's and that holds no verified release runs its gates on its own machine, and lines 233-235 say that a hub whose language row this machine keeps off has no such fallback. I have not checked which applies to this hub. Decision record line 184 names `--host local` for the D7 before and after cost calls only, not for card gates.
- 12-19 20:24 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 20:24 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 20:24 settle by ly:RELAY: batched the held-turn notice #10370 of ly:test-cut-gate-report:weaver, because an answerer works on its question #10369
- 12-19 20:24 settle by ly:RELAY: started an answerer for question #10369 from ly:test-cut-gate-report:weaver, because an answerer reads the run's records before its question reaches the orch
- 12-19 20:15 settle by ly:RELAY: handed question #10348 on to ly:orch, because the answerer escalated: The records do not answer it; the cases are 'needs a view across runs' and 'in doubt'. The weaver of test-cut-gate-report says the card 9 gate is refused by the farm, with card 9 edits uncommitted: 'the farm on septim takes no run of this hub: the farm runs lym build eb04cb4e8217 and this hub's is build 5853f43432d0, and this machine holds no verified release'. It needs septim able to take this hub, or permission to run the card and batch gates with this machine as host (--host). The decision record names --host local only for D7's before and after measuring calls (D7: 'lym gate test --tier 1 --no-carry --host local ./internal/gatecli'), and neither it nor the plan (00-overview.md, 09-farm-tier0-tables.md) says which host the card and batch gates use. The timed-host rule covers only calls whose times are compared, so it settles nothing here. Changing the gate host or septim's build is for the orch to decide.
- 12-19 20:15 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 20:15 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 20:15 settle by ly:RELAY: batched the held-turn notice #10349 of ly:test-cut-gate-report:weaver, because an answerer works on its question #10348
- 12-19 20:15 settle by ly:RELAY: started an answerer for question #10348 from ly:test-cut-gate-report:weaver, because an answerer reads the run's records before its question reaches the orch
- 12-19 20:06 settle by ly:RELAY: relayed ly:orch's answer to question #10332 to ly:test-cut-gate-report:weaver, because the orch answered the forward of the question
- 12-19 20:05 settle by ly:RELAY: handed question #10332 on to ly:orch, because the answerer escalated: The run's board entry and decision record say nothing about restoring a farm that refuses this hub's lym build, or about when it takes the hub again. Two hand-on cases hold: the question asks for a step only the operator can take (a run of the peer setup script on septim), and saying when the farm takes this hub needs a view across runs and machines. docs/gate-farm.md in the run's worktree says the farm's lym changes by a signed release or by a run of the peer setup script with the operator's lym. The weaver reports cards 5, 7 and 8 committed at 176a96bab, a clean worktree, and verify gate evaluation 1 refused at tier1 with no failing test (farm lym build 3c205b29df1f, hub eb04cb4e8217, no verified release on that machine). The weaver is waiting to rerun the gate.
- 12-19 20:05 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 20:05 settle by ly:RELAY: filed the user note step-test-cut-gate-repo-f9c01ed5 for test-cut-gate-report, because a run agent asked for a step only the operator can take, and the board holds it until the run moves on
- 12-19 20:05 settle by ly:RELAY: started an answerer for question #10332 from ly:test-cut-gate-report:weaver, because an answerer reads the run's records before its question reaches the orch
- 12-19 18:30 settle by ly:orch: resume, because Hold lifted after testtiming-redundancy-memory landed; Weave was interrupted by the reboot
- 12-19 18:30 settle by ly:orch: hold lift, because testtiming-redundancy-memory landed as dea5cc256; the redundancy measurement is bounded now
- 12-19 18:30 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 17:45 settle by ly:orch: hold: Waits for testtiming-redundancy-memory to land: its testtiming -redundancy calls hung Neve on 2026-12-19
- 12-19 17:45 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 17:15 board-write by operator: replaced the decision record of T10 test-cut-gate-report
- 12-19 17:15 settle by ly:orch: decision add: F6: keep the gateLoadRefusal way-forward test, because The branch choice is behaviour only this test holds, and no row or flow reaching gateLoadRefusal is verified to take it; deleting it would drop the rule.
- 12-19 17:15 board-write by operator: replaced the decision record of T10 test-cut-gate-report
- 12-19 17:15 settle by ly:orch: decision add: F5: one Compute table test, because D4 asks for one Compute test per report; a table keeps every world as a row while cutting the test count, which is this task's aim.
- 12-19 17:14 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 16:18 board-write by operator: changed T10 test-cut-gate-report: discussed, record_body_sha256
- 12-19 16:17 settle by arbiter: driver restep at awaiting of Discussion-Bouncer: arbiter resume
- 12-19 16:17 settle by arbiter: driver spawn at awaiting of Discussion-Bouncer: arbiter spawned, to attempt-2
- 12-19 16:17 settle by arbiter: circling accept: Discussion-Bouncer round 2, because Hard-cap at round 2 with no BLOCKING finding. The two open design findings, F11 (TestFarmBar lacked a PeerUnlisted row) and F12 (D6's count bound missed subtest calls), are both answered by the round-2 fixer's edits now in decision-record.md: D2 requires the new TestFarmBar PeerUnlisted row and the widened PeerSSHUnmatched want before any stayWithNoFarm subtest goes, and D6 states that the count gate counts subtest calls and makes the merge card delete a covered test. The fix in place answers both.
- 12-19 16:05 settle by ly:orch: resume
- 12-19 16:05 settle by ly:orch: circling continue: Discussion-Bouncer round 1
- 12-19 16:05 settle by ly:orch: decision add: Order against farm-keep-runs-on-septim, because The other run is in Code-Burler-Fix and will almost surely land first; a depends_on would hold this run in Discussion for nothing.
- 12-19 16:05 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 16:05 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 16:05 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 16:05 settle by arbiter: driver spawn at awaiting of Discussion-Bouncer: arbiter spawned, to attempt-1
- 12-19 15:38 run-start by ly:DOBBY: started the run's first pass
- 12-19 15:18 board-write by ly:orch: changed T10 test-cut-gate-report: body
- 12-19 14:59 board-write by ly:orch: changed T10 test-cut-gate-report: body
- 12-19 14:25 board-write by ly:orch: changed T10 test-cut-gate-report: depends_on
- 12-19 14:21 board-write by ly:orch: changed T10 test-cut-gate-report: profile none → light
- 12-19 14:20 board-write by ly:orch: changed T10 test-cut-gate-report: released, status draft → none, because Operator's go-ahead 2026-12-19: ten parallel tapestry test cuts.
- 12-19 14:20 board-write by ly:orch: changed T10 test-cut-gate-report: depends_on
- 12-19 14:20 board-write by ly:orch: created T10 test-cut-gate-report (task)

## T9 test-cut-webster

- 12-20 07:30 board-write by operator: removed T9 test-cut-webster
- 12-20 07:21 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-20 07:21 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-20 07:21 settle by ly:orch: resume, because F5 ruled and the round accepted
- 12-20 07:21 settle by ly:orch: circling accept: Code-Bouncer round 1, because F5 only asks to keep narrow assertions; the orch rule accepts a review escalation over narrower tests
- 12-20 07:21 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-20 07:21 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-20 07:21 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 21:21 settle by ly:RELAY: relayed ly:orch's answer to question #10402 to ly:test-cut-webster:code-burler-fix, because the orch answered the forward of the question
- 12-19 21:21 settle by ly:RELAY: handed question #10402 on to ly:orch, because the answerer escalated: The run's records do not say how to pass the verify gate when the farm runs another lym build. The board entry asks only that "Every gate passes." The decision record and the plan name no other way to run the verify, and lym gate timed-host-rule covers only timed calls whose times are compared, not a verify. Two of the orch cases hold. It needs a view across runs and machines (septim's lym build, this hub's, a release on neve), and installing a build there or accepting a local verify pass in place of the farm's is outside what the records grant. The asker reports that lym gate test --gate code-burler-fix --host local passed at head fe7a460b6 (1818 discovered, 0 failed, 6 skipped), as did the cmd/lym file-length test it skips; I did not verify either result. Farm runs septim lym build db05ed9faf4e, the hub's is 78a670ff7418, and neve holds no verified release, as the asker reports.
- 12-19 21:21 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 21:21 settle by ly:RELAY: started an answerer for question #10402 from ly:test-cut-webster:code-burler-fix, because an answerer reads the run's records before its question reaches the orch
- 12-19 20:04 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 18:30 settle by ly:orch: hold lift, because testtiming-redundancy-memory landed as dea5cc256; the redundancy measurement is bounded now
- 12-19 17:45 settle by ly:orch: hold: Waits for testtiming-redundancy-memory to land: its testtiming -redundancy calls hung Neve on 2026-12-19
- 12-19 17:44 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 17:40 settle by piecer: the piecer settled the run-notice driver-dead|running|1797695941457279212 with respawn, because The dobby reported run test-cut-webster running at Weave with its driver strand dead since 2026-12-19T15:59:01Z; the run was not paused or halted. I ran `lym loom start`, which returned ok with driver go, and the status then showed a new trace (91d7b687e580027a) and a new vcs revision at Weave, so the run moved on under a live driver.
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 15:58 settle by ly:RELAY: dropped the run-watch item of test-cut-webster, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-19 15:58 settle by arbiter: driver restep at awaiting of Plan-Bouncer: arbiter resume
- 12-19 15:58 settle by arbiter: driver spawn at awaiting of Plan-Bouncer: arbiter spawned, to attempt-3
- 12-19 15:58 settle by arbiter: circling continue: Plan-Bouncer round 1, because Budget escalation at plan round 1, below the hard cap. The one open BLOCKING ledger entry, card21-study-preamble-and-index-not-updated (review F9, relabelled BLOCKING by the judge), is not deferred by the fixer, so the accept is closed and the continue is open. The fixer reports F9 fixed and the verifier confirms card 21 now targets the study and its index; the next round confirms it and drives the carried focus entries.
- 12-19 15:52 board-write by operator: replaced the decision record of T9 test-cut-webster
- 12-19 15:52 settle by ly:orch: decision add: Plan review's undriven focus entries are accepted, because The redundancy report after the cut and the code review check each deleted test against the kept rows, which catches a dropped rule at lower cost than a full branch-by-branch plan read.
- 12-19 15:51 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 15:37 settle by ly:RELAY: relayed the answerer's answer to question #10115 to ly:test-cut-webster:plan, because the answerer answered within the run's records
- 12-19 15:37 settle by ly:RELAY: recorded the answerer's decision "The redundancy criterion follows the per-task report; D6's tented reset step is not dropped" on question #10115 from ly:test-cut-webster:plan, because the run's records settle the call, so lym recorded it and the orch reads it in the batched report; it rests on: Decision record: 'Added after Discussion (parent, 2026-12-19): The redundancy report runs per task with tier tags into its own scratch file' (The file is not committed; the plan names the stderr line and the candidate list as the evidence), the acceptance criterion on docs/benchmarks/test-redundancy.md and D11; D6 'reset: host and tented, the pair's own branch only, planted links refused, the records push'; Constraints, PATTERN-test-speed 'tests call t.Parallel unless they touch process-global state'.
- 12-19 15:37 board-write by operator: replaced the decision record of T9 test-cut-webster
- 12-19 15:37 settle by ly:RELAY: started an answerer for question #10115 from ly:test-cut-webster:plan, because an answerer reads the run's records before its question reaches the orch
- 12-19 15:18 board-write by operator: replaced the decision record of T9 test-cut-webster
- 12-19 15:18 settle by ly:orch: decision add: The redundancy report runs per task with tier tags into its own scratch file, because With integration,tmux tierSelection judges tier0 alone, so every tier1 test lands in no coverage; tier tags are refused by the committed report's tags header, and ten concurrent test-cut runs splicing docs/benchmarks/test-redundancy.md would conflict at landing.
- 12-19 15:09 board-write by operator: changed T9 test-cut-webster: discussed, record_body_sha256
- 12-19 14:59 settle by ly:orch: decision add: Round-2 calls: no run-level flow, and the review's fixes for F1, F3, F4 and F5, because No LLM stand-in exists and the operator bars imitations, so outcomes that need an agent go to core rows; the other four fixes are the review's own and need no design.
- 12-19 14:59 settle by arbiter: driver restep at awaiting of Discussion-Bouncer: arbiter resume
- 12-19 14:59 settle by arbiter: driver spawn at awaiting of Discussion-Bouncer: arbiter spawned, to attempt-2
- 12-19 14:58 settle by arbiter: circling continue: Discussion-Bouncer round 2, its segment's extra round past the hard cap granted, because Arbiter: the open BLOCKING findings are one fixer round short of closing. d5-run-level-flow-unbuildable (F2) is settled by the added entry 'D5 drops the run-level flow', which the fixer carries into D5 and its criterion; d3-cli-stand-ins-open-to-new-use's remaining gaps are settled by the added entries on recover-batch's agent path and on configengine.Set for gate and fabric config.
- 12-19 14:58 settle by arbiter: decision add: New flows write gate and fabric config through configengine.Set, because PATTERN-test-stand-ins already names the writer: 'a config file by configengine.Set over that module's template. The test edits no byte of either.' The fixer's premise that gateslot offers no writer that sets a tier misses configengine.Set, so neither of its options, an exemption or a blanket standing fake, is needed.
- 12-19 14:58 settle by arbiter: decision add: recover-batch's agent path stays out of D6's bracket flow, because D3 and the fifth acceptance criterion bar new use of shuttlefake.Reed and the CLI's master starters, so a flow over the spawn path cannot be built; D6 already settles the same case for fix-plan and fix-verify the same way.
- 12-19 14:58 settle by arbiter: decision add: D5 drops the run-level flow, because The only runner a test has runs over shuttlefake.Reed and shuttlefake.Engine, which D3 bars from new tests, and a batch begins only when a Master agent calls the webster verbs, so the flow cannot be built inside this task; building the LLM stand-in lies outside Scope. The added entry's last sentence already gives the core row as the home of such outcomes, so the board entry's 'No rule is left untested' holds.
- 12-19 14:57 settle by ly:orch: decision add: Deletion goes by the redundancy report, one card per package, because The operator's call (2026-12-19): deleting tests is mechanical once a tool names the redundant ones, and per-test cards spend planner quota on work that needs no design.
- 12-19 14:44 settle by ly:RELAY: dropped the run-post item of test-cut-webster, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-19 14:44 settle by ly:RELAY: dropped the run-post item of test-cut-webster, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-19 14:44 settle by ly:RELAY: dropped the run-watch item of test-cut-webster, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-19 14:44 settle by ly:orch: resume
- 12-19 14:44 settle by arbiter: driver spawn at awaiting of Discussion-Bouncer: arbiter spawned, to attempt-1
- 12-19 14:44 settle by ly:orch: circling continue: Discussion-Bouncer round 1, the arbiter's attempt 1 ended
- 12-19 14:44 settle by ly:orch: decision add: D3 exempts no stand-in of another module, because PATTERN-test-stand-ins bars stand-ins for another repository module, and the operator bars tests that imitate real behaviour; a cut that adds new fakes would trade one debt for another.
- 12-19 14:44 settle by ly:orch: decision add: D11 runs testtiming with the report's tags, because It keeps the criterion that no deleted test is the only holder of a rule, with a command that runs, and stays inside the task's scope.
- 12-19 14:44 settle by ly:orch: decision add: No PATTERN entry of its own for the webster cut, because Every instruction for one job exists once; ten near-identical per-package entries would breach PATTERN.md's headroom and say the same thing ten times.
- 12-19 14:21 board-write by ly:orch: changed T9 test-cut-webster: profile none → light
- 12-19 14:20 run-start by ly:DOBBY: started the run's first pass
- 12-19 14:20 board-write by ly:orch: changed T9 test-cut-webster: released, status draft → none, because Operator's go-ahead 2026-12-19: ten parallel tapestry test cuts.
- 12-19 14:19 board-write by ly:orch: created T9 test-cut-webster (task)

## test-fold-viewcli

- 12-20 07:21 settle by ly:RELAY: relayed the answerer's answer to question #10438 to ly:test-fold-viewcli:darn, because the answerer answered within the run's records
- 12-20 07:21 settle by ly:RELAY: started an answerer for question #10438 from ly:test-fold-viewcli:darn, because an answerer reads the run's records before its question reaches the orch
- 12-20 07:16 run-start by ly:DOBBY: started the run's first pass
- 12-19 21:01 board-write by ly:orch: changed T25 test-fold-viewcli: body, because Name the measure calls so no run asks for them
- 12-19 20:27 board-write by ly:orch: changed T25 test-fold-viewcli: released, status draft → none, because Second test-cut wave after the ideengine pilot cut 44 percent
- 12-19 20:26 board-write by ly:orch: created T25 test-fold-viewcli (task), because The ideengine pilot cut processes and git calls by 44 percent; the wave goes on down the cost ranking as darn tasks

## stale-branch-baseline-halt

- 12-20 07:13 settle by ly:RELAY: relayed ly:orch's answer to question #10425 to ly:stale-branch-baseline-halt:code-burler-fix, because the orch answered the forward of the question
- 12-20 07:13 settle by ly:RELAY: handed question #10425 on to ly:orch, because the answerer escalated: The case that holds is a design choice the record leaves open, and I am in doubt about the sites. The decision record's "What to do" says to merge and re-run "when a verify step of its own ends budget-only with `BudgetBaselinesBehind` set", and to halt "when the merge does not succeed". That wording covers verify steps generally, so options A (partial) and C (only the loom verify gate) would each leave some of them halting, and recording C would narrow the stated goal. The record does not say whether a conflict-free-only merge (abort on conflict, halt) is an acceptable form at the webster run gate, weaver plan verify, weaver batch gate and PR-Review head check. It also states no exclusion of the mid-batch weaver batch gate: the design decision it quotes says only that "the gate does not merge, and does not judge against the merge base's baseline". The asker recommends A; its full options are A (conflict-free-only merge at the webster run gate and weaver plan verify), B (A plus the weaver batch gate and PR-Review head check) and C (no more sites). B is the only option that reaches all the sites the asker lists as still halting, and it is new code with tests in webster, weaver and landingshed. The asker reports F2-F7 fixed and committed, and waits on F1 only.
- 12-20 07:13 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-20 07:13 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-20 07:13 settle by ly:RELAY: batched the held-turn notice #10430 of ly:stale-branch-baseline-halt:code-burler-fix, because an answerer works on its question #10425
- 12-20 07:12 settle by ly:RELAY: started an answerer for question #10425 from ly:stale-branch-baseline-halt:code-burler-fix, because an answerer reads the run's records before its question reaches the orch
- 12-19 20:50 run-start by ly:DOBBY: started the run's first pass
- 12-19 20:28 board-write by ly:orch: changed T6 stale-branch-baseline-halt: depends_on, because Deps audit: shares no path with farm-gate-drops-update-files and needs nothing it makes
- 12-19 18:51 board-write by ly:triage: changed T6 stale-branch-baseline-halt: released, status draft → none, because triage of note stale-branch-baseline-halt: a bug task with no operator hold is released by the triage agent
- 12-19 18:51 board-write by ly:triage: changed T6 stale-branch-baseline-halt: depends_on, because triage of note stale-branch-baseline-halt: the waits its triage-line item names
- 12-19 18:51 board-write by ly:triage: changed T6 stale-branch-baseline-halt: body, handle B1 → T6, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because triage of note stale-branch-baseline-halt: a bug note alone makes one darn task, profile solid as a wide change

## cold-restore-bytes-in-lym

- 12-20 07:12 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 20:01 run-start by ly:DOBBY: started the run's first pass
- 12-19 19:59 board-write by ly:orch: changed T20 cold-restore-bytes-in-lym: released, status draft → none, because Release R1 option 1 now
- 12-19 19:59 board-write by ly:orch: created T20 cold-restore-bytes-in-lym (task); merged R1 cold-restore-measure into cold-restore-bytes-in-lym, because Operator chose option 1 for R1: build the cold restore measurement into lym

## T22 remove-card-ranged-references

- 12-20 07:11 board-write by ly:triage: changed T22 remove-card-ranged-references: released, status draft → none, because triage of note remove-card-ranged-references: released by the triage agent's release write
- 12-20 07:10 board-write by ly:triage: changed T22 remove-card-ranged-references: depends_on, because triage of note remove-card-ranged-references: the waits its line item names
- 12-20 07:09 board-write by ly:triage: changed T22 remove-card-ranged-references: handle B3 → T22, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because triage of note remove-card-ranged-references: a lone bug note, darn light by board entry-types

## T18 cost-finding-baseline-provenance

- 12-20 07:11 board-write by ly:triage: changed T18 cost-finding-baseline-provenance: released, status draft → none, because triage of note cost-finding-baseline-provenance: released by the triage agent's release write
- 12-20 07:10 board-write by ly:triage: changed T18 cost-finding-baseline-provenance: depends_on, because triage of note cost-finding-baseline-provenance: the waits its line item names
- 12-20 07:09 board-write by ly:triage: changed T18 cost-finding-baseline-provenance: handle E3 → T18, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because triage of note cost-finding-baseline-provenance: a lone enhancement note, darn light by board entry-types

## T14 finalize-unrun-gate-escalation

- 12-20 07:10 board-write by ly:triage: changed T14 finalize-unrun-gate-escalation: released, status draft → none, because triage of note finalize-unrun-gate-escalation: released by the triage agent's release write
- 12-20 07:10 board-write by ly:triage: changed T14 finalize-unrun-gate-escalation: depends_on, because triage of note finalize-unrun-gate-escalation: the board notice asks a chain after test-fold-verifytree on internal/verifytree
- 12-20 07:10 board-write by ly:triage: changed T14 finalize-unrun-gate-escalation: depends_on, because triage of note finalize-unrun-gate-escalation: the waits its line item names
- 12-20 07:09 board-write by ly:triage: changed T14 finalize-unrun-gate-escalation: handle B2 → T14, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because triage of note finalize-unrun-gate-escalation: a lone bug note, darn solid since it changes how a landing halts

## test-fold-adoptcli

- 12-20 07:09 settle by ly:RELAY: relayed the answerer's answer to question #10417 to ly:test-fold-adoptcli:darn, because the answerer answered within the run's records
- 12-20 07:09 settle by ly:RELAY: batched the held-turn notice #10420 of ly:test-fold-adoptcli:darn, because an answerer works on its question #10417
- 12-20 07:08 settle by ly:RELAY: started an answerer for question #10417 from ly:test-fold-adoptcli:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 21:37 run-start by ly:DOBBY: started the run's first pass
- 12-19 21:01 board-write by ly:orch: changed T23 test-fold-adoptcli: body, because Name the measure calls so no run asks for them
- 12-19 20:27 board-write by ly:orch: changed T23 test-fold-adoptcli: released, status draft → none, because Second test-cut wave after the ideengine pilot cut 44 percent
- 12-19 20:26 board-write by ly:orch: created T23 test-fold-adoptcli (task), because The ideengine pilot cut processes and git calls by 44 percent; the wave goes on down the cost ranking as darn tasks

## T7 test-fold-hubreconcile

- 12-20 07:04 board-write by operator: removed T7 test-fold-hubreconcile
- 12-19 21:30 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 20:31 settle by ly:RELAY: relayed the answerer's answer to question #10375 to ly:test-fold-hubreconcile:darn, because the answerer answered within the run's records
- 12-19 20:30 settle by ly:RELAY: started an answerer for question #10375 from ly:test-fold-hubreconcile:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 20:27 run-start by ly:DOBBY: started the run's first pass
- 12-19 20:27 board-write by ly:orch: changed T7 test-fold-hubreconcile: released, status draft → none, because Second test-cut wave after the ideengine pilot cut 44 percent
- 12-19 20:26 board-write by ly:orch: created T7 test-fold-hubreconcile (task), because The ideengine pilot cut processes and git calls by 44 percent; the wave goes on down the cost ranking as darn tasks

## T22 test-fold-cleanupcli

- 12-19 21:40 board-write by operator: removed T22 test-fold-cleanupcli
- 12-19 21:24 settle by ly:RELAY: relayed the answerer's answer to question #10406 to ly:test-fold-cleanupcli:darn, because the answerer answered within the run's records
- 12-19 21:24 settle by ly:RELAY: batched the held-turn notice #10407 of ly:test-fold-cleanupcli:darn, because an answerer works on its question #10406
- 12-19 21:23 settle by ly:RELAY: started an answerer for question #10406 from ly:test-fold-cleanupcli:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 21:01 board-write by ly:orch: changed T22 test-fold-cleanupcli: body, because Name the measure calls so no run asks for them
- 12-19 20:27 board-write by ly:orch: changed T22 test-fold-cleanupcli: released, status draft → none, because Second test-cut wave after the ideengine pilot cut 44 percent
- 12-19 20:26 board-write by ly:orch: created T22 test-fold-cleanupcli (task), because The ideengine pilot cut processes and git calls by 44 percent; the wave goes on down the cost ranking as darn tasks

## T14 test-cut-board-creel-slack

- 12-19 21:21 board-write by operator: removed T14 test-cut-board-creel-slack
- 12-19 18:31 settle by ly:orch: hold lift, because testtiming-redundancy-memory landed as dea5cc256; the redundancy measurement is bounded now
- 12-19 17:46 settle by ly:orch: hold: Waits for testtiming-redundancy-memory to land: its testtiming -redundancy calls hung Neve on 2026-12-19
- 12-19 17:46 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-notice item with its orch instruction, because the orch verdict of the item's kind
- 12-19 15:56 settle by ly:RELAY: dropped the run-watch item of test-cut-board-creel-slack, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-19 15:56 settle by arbiter: driver restep at awaiting of Plan-Bouncer: arbiter resume
- 12-19 15:56 settle by arbiter: driver spawn at awaiting of Plan-Bouncer: arbiter spawned, to attempt-1
- 12-19 15:55 settle by arbiter: circling continue: Plan-Bouncer round 1
- 12-19 15:44 board-write by operator: replaced the decision record of T14 test-cut-board-creel-slack
- 12-19 15:44 settle by ly:orch: decision add: TestTriageStart keeps its six refusals as rows over its one hub, because Each refusal is a rule only boardcli holds, and as rows of one table over a hub the test already builds they cost no new hub; the cut targets hubs and duplicate tests, not rules.
- 12-19 15:44 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 15:18 board-write by operator: replaced the decision record of T14 test-cut-board-creel-slack
- 12-19 15:18 settle by ly:orch: decision add: The redundancy report runs per task with tier tags into its own scratch file, because With integration,tmux tierSelection judges tier0 alone, so every tier1 test lands in no coverage; tier tags are refused by the committed report's tags header, and ten concurrent test-cut runs splicing docs/benchmarks/test-redundancy.md would conflict at landing.
- 12-19 15:05 board-write by operator: changed T14 test-cut-board-creel-slack: discussed, record_body_sha256
- 12-19 14:58 settle by ly:orch: decision add: Deletion goes by the redundancy report, one card per package, because The operator's call (2026-12-19): deleting tests is mechanical once a tool names the redundant ones, and per-test cards spend planner quota on work that needs no design.
- 12-19 14:22 board-write by ly:orch: changed T14 test-cut-board-creel-slack: profile none → light
- 12-19 14:20 run-start by ly:DOBBY: started the run's first pass
- 12-19 14:20 board-write by ly:orch: changed T14 test-cut-board-creel-slack: released, status draft → none, because Operator's go-ahead 2026-12-19: ten parallel tapestry test cuts.
- 12-19 14:20 board-write by ly:orch: created T14 test-cut-board-creel-slack (task)

## T11 test-cut-reed

- 12-19 21:10 board-write by operator: removed T11 test-cut-reed
- 12-19 20:53 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 20:53 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-3
- 12-19 20:52 settle by arbiter: circling continue: Code-Bouncer round 1
- 12-19 18:41 settle by ly:RELAY: mailed ly:orch the chase item with its orch instruction, because the orch verdict of the item's kind
- 12-19 18:31 settle by ly:orch: hold lift, because testtiming-redundancy-memory landed as dea5cc256; the redundancy measurement is bounded now
- 12-19 18:30 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 17:46 settle by ly:orch: hold: Waits for testtiming-redundancy-memory to land: its testtiming -redundancy calls hung Neve on 2026-12-19
- 12-19 17:45 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-notice item with its orch instruction, because the orch verdict of the item's kind
- 12-19 15:58 settle by arbiter: driver restep at awaiting of Plan-Bouncer: arbiter resume
- 12-19 15:58 settle by arbiter: driver spawn at awaiting of Plan-Bouncer: arbiter spawned, to attempt-2
- 12-19 15:58 settle by arbiter: circling accept: Plan-Bouncer round 2
- 12-19 15:57 board-write by operator: replaced the decision record of T11 test-cut-reed
- 12-19 15:57 settle by arbiter: decision add: Reedengine's tier0 tests of no admitted kind are folded, not admitted, because Plan review round 2 finding F1 offered two fixes; the round 2 fixer took the second, which keeps the criterion true without widening it, so the review segment ends at its hard cap with that fix in place.
- 12-19 15:39 board-write by operator: replaced the decision record of T11 test-cut-reed
- 12-19 15:18 board-write by operator: replaced the decision record of T11 test-cut-reed
- 12-19 15:18 settle by ly:orch: decision add: The redundancy report runs per task with tier tags into its own scratch file, because With integration,tmux tierSelection judges tier0 alone, so every tier1 test lands in no coverage; tier tags are refused by the committed report's tags header, and ten concurrent test-cut runs splicing docs/benchmarks/test-redundancy.md would conflict at landing.
- 12-19 15:05 board-write by operator: changed T11 test-cut-reed: discussed, record_body_sha256
- 12-19 15:05 settle by arbiter: driver restep at awaiting of Discussion-Bouncer: arbiter resume
- 12-19 15:05 settle by arbiter: driver spawn at awaiting of Discussion-Bouncer: arbiter spawned, to attempt-1
- 12-19 15:05 settle by arbiter: circling accept: Discussion-Bouncer round 2
- 12-19 14:58 settle by ly:orch: decision add: Deletion goes by the redundancy report, one card per package, because The operator's call (2026-12-19): deleting tests is mechanical once a tool names the redundant ones, and per-test cards spend planner quota on work that needs no design.
- 12-19 14:21 board-write by ly:orch: changed T11 test-cut-reed: profile none → light
- 12-19 14:21 run-start by ly:DOBBY: started the run's first pass
- 12-19 14:20 run-start by ly:DOBBY: started the run's first pass
- 12-19 14:20 board-write by ly:orch: changed T11 test-cut-reed: released, status draft → none, because Operator's go-ahead 2026-12-19: ten parallel tapestry test cuts.
- 12-19 14:20 board-write by ly:orch: created T11 test-cut-reed (task)

## test-fold-machinecli

- 12-19 21:01 settle by ly:RELAY: relayed ly:orch's answer to question #10388 to ly:test-fold-machinecli:darn, because the orch answered the forward of the question
- 12-19 21:01 settle by ly:orch: decision add: Before from the farm baseline, after from one farm call, because Process and git call counts do not depend on the host, and the farm baseline is the measured before on septim; a base checkout and local calls cost Neve for nothing.
- 12-19 21:01 settle by ly:RELAY: handed question #10388 on to ly:orch, because the answerer escalated: The question asks the answerer to provide a checkout of the merge base a4c89e3b1 outside the run's worktree, which needs a view across runs (a checkout of another commit). The entry's Measure section requires the before and after figures "from the gate's cost figures, measured on the same host", so the asker's fallback to the septim tier2 figure from lym gate report does not meet it for a run on neve. The record has no Added after Discussion entry and no plan, and names neither a base checkout nor local times. For the orch's answer, `lym gate timed-host-rule` asks every compared timed call to pass one --host value: farm when a farm peer serves Go, local only when none does or the record names local times.
- 12-19 21:01 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 21:00 settle by ly:RELAY: started an answerer for question #10388 from ly:test-fold-machinecli:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 20:56 run-start by ly:DOBBY: started the run's first pass
- 12-19 20:27 board-write by ly:orch: changed T8 test-fold-machinecli: released, status draft → none, because Second test-cut wave after the ideengine pilot cut 44 percent
- 12-19 20:26 board-write by ly:orch: created T8 test-fold-machinecli (task), because The ideengine pilot cut processes and git calls by 44 percent; the wave goes on down the cost ranking as darn tasks

## test-fold-ideengine

- 12-19 20:59 landing by ly:DOBBY: test-fold-ideengine: landed as a4c89e3b1578
- 12-19 20:58 board-write by operator: removed T13 test-fold-ideengine
- 12-19 20:48 settle by ly:RELAY: relayed the answerer's answer to question #10383 to ly:test-fold-ideengine:describe, because the answerer answered within the run's records
- 12-19 20:48 settle by ly:RELAY: started an answerer for question #10383 from ly:test-fold-ideengine:describe, because an answerer reads the run's records before its question reaches the orch
- 12-19 20:17 settle by ly:RELAY: relayed ly:orch's answer to question #10355 to ly:test-fold-ideengine:darn, because the orch answered the forward of the question
- 12-19 20:17 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 20:16 settle by ly:orch: decision add: One more tier2 run for the after figures, because The failed run ended the Spawn scenario early, so its cost figures are no after figure; the pilot's whole point is that comparison.
- 12-19 20:16 settle by ly:RELAY: handed question #10355 on to ly:orch, because the answerer escalated: I am in doubt, and a second tier2 run would exceed what the records I can read grant. The entry asks for before and after figures "from the gate's cost figures" but states no number of calls, and the decision record has no Added after Discussion entry allowing any. The writer's instructions say to run only the measurement calls the parent's answer allows, within its limits. The question speaks of "the allowed tier2 run", a limit set outside the entry and the record, and the timed host rule (lym gate timed-host-rule) counts a repeat among the allowed calls, one past the limit being reported to the parent. So the orch decides whether to allow one more `lym gate test --tier tier2 ./internal/ideengine` after the fix in b519421ae. Note for that answer: the question's call passes no --host, and the timed host rule asks every compared timed call to pass one, --host farm when a farm peer's scoper serves Go, else --host local, the same as the before figures.
- 12-19 20:16 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 20:16 settle by ly:RELAY: started an answerer for question #10355 from ly:test-fold-ideengine:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 20:15 settle by ly:RELAY: started an answerer for question #10347 from ly:test-fold-ideengine:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 20:06 run-start by ly:DOBBY: started the run's first pass
- 12-19 20:04 board-write by ly:orch: changed T13 test-fold-ideengine: released, because The pilot gates the further wave
- 12-19 20:04 board-write by ly:orch: changed T13 test-fold-ideengine: released, status draft → none, because Re-release the pilot as darn
- 12-19 20:04 board-write by ly:orch: changed T13 test-fold-ideengine: profile light → none, recipe tapestry → darn, because Operator: the pilot runs as darn; the brief already names the tests to fold and the measure
- 12-19 20:04 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 20:04 settle by ly:orch: cancel --remove, because Operator switches the pilot from tapestry to darn: the brief already names the tests to fold and the measure
- 12-19 20:04 board-write by operator: changed T13 test-fold-ideengine: status running · Discussion-Write → draft
- 12-19 19:58 run-start by ly:DOBBY: started the run's first pass
- 12-19 19:58 board-write by ly:orch: changed T13 test-fold-ideengine: released
- 12-19 19:58 board-write by ly:orch: changed T13 test-fold-ideengine: released, status draft → none, because Release the pilot now
- 12-19 19:58 board-write by ly:orch: created T13 test-fold-ideengine (task), because Pilot named by test-cut-rank-by-cost (bd32b873c); its landing decides the rest of the wave

## T41 gate-test-output-hint

- 12-19 20:52 board-write by ly:triage: changed T41 gate-test-output-hint: released, status draft → none, because triage agent: release of the darn task made from note gate-test-output-hint
- 12-19 20:52 board-write by ly:triage: changed T41 gate-test-output-hint: depends_on, because triage agent: the waits the line names for gate-test-output-hint
- 12-19 20:52 board-write by ly:triage: changed T41 gate-test-output-hint: handle E3 → T41, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because triage agent: note gate-test-output-hint alone; enhancement -> darn light, packages shared with no other listed note

## T39 merge-in-landing-old-commit

- 12-19 20:52 board-write by ly:triage: changed T39 merge-in-landing-old-commit: released, status draft → none, because triage agent: release of the darn task made from note merge-in-landing-old-commit
- 12-19 20:52 board-write by ly:triage: changed T39 merge-in-landing-old-commit: depends_on, because triage agent: the waits the line names for merge-in-landing-old-commit
- 12-19 20:51 board-write by ly:triage: changed T39 merge-in-landing-old-commit: handle B1 → T39, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because triage agent: note merge-in-landing-old-commit alone; bug -> darn, solid for data risk (a lost merge commit)

## U1 septim-wsl-memory-48gb

- 12-19 20:47 board-write by ly:triage: changed U1 septim-wsl-memory-48gb: triage_skip, because note septim-wsl-memory-48gb is type user (entry-types: never a task) and waits on another machine
- 12-19 20:46 board-write by ly:orch: created U1 septim-wsl-memory-48gb (note), because The farm RAM root and twelve slots share 32 GB while septim has 64 GB

## dobby-pass-wave-followup-004f87

- 12-19 20:44 settle by ly:orch: hold lift, because The leave request never reached the orch; the orch answers it now
- 12-19 20:43 settle by piecer: the piecer settled the chase idle-Darn-Write-1797709909 with hold, because Run dobby-pass-wave-followup-004f87 stood at Darn-Write with every agent idle since 19:51:49Z and had not moved by 20:42Z; the dobby nudge (creel 10377, 20:32:29Z) got no reply, so a second nudge would repeat it. Darn's last post was a leave request (creel 10375, 20:30:35Z) for four measured gate calls, a design or resource call the piecer does not take, so I held the run with `lym tender pause --hold` (paused 21:43:06 local, Darn interrupted) so it does not go on unasked; the orch should answer that leave request before resuming.
- 12-19 20:43 settle by ly:piecer: hold: Piecer stop: run dobby-pass-wave-followup-004f87 idle at Darn-Write since 19:51:49Z; the dobby nudge (creel 10377, 20:32:29Z) got no reply, and a further nudge would repeat it. Darn's last post was a leave request (creel 10375, 20:30:35Z) that asks for four measured gate calls, a call on run design the piecer does not take; the run has not moved since. Holding so the run does not go on unasked; the orch decides the leave question.
- 12-19 20:43 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 19:49 run-start by ly:DOBBY: started the run's first pass
- 12-19 19:48 board-write by ly:orch: changed T18 dobby-pass-wave-followup-004f87: released
- 12-19 19:48 board-write by ly:orch: changed T18 dobby-pass-wave-followup-004f87: released, status draft → none, because Release now while the load is live
- 12-19 19:48 board-write by ly:orch: changed T18 dobby-pass-wave-followup-004f87: profile none → research, recipe none → darn, because A measurement with a committed report
- 12-19 19:48 board-write by ly:orch: changed T18 dobby-pass-wave-followup-004f87: handle R2 → T18, kind note → task, status none → draft
- 12-19 19:48 board-write by ly:orch: changed R2 dobby-pass-wave-followup-004f87: handle E3 → R2, labels, triage_skip, because Operator: take E3 now; the hub drives about twelve runs on a deployed build holding 5b909d441
- 12-19 14:46 board-write by ly:orch: changed E3 dobby-pass-wave-followup-004f87: project gate-speed → unattended-nights

## T3 lym-long-lived-heap-cut

- 12-19 20:38 board-write by ly:orch: changed T3 lym-long-lived-heap-cut: released, status draft → none, because Memory cut is the operator priority
- 12-19 20:38 board-write by ly:orch: changed T3 lym-long-lived-heap-cut: depends_on, because Shares dobbyengine, gatecli, loomcli and runpusher with these tasks
- 12-19 20:38 board-write by ly:orch: created T3 lym-long-lived-heap-cut (task); merged F1 wait-process-li-6068b4-decisions into lym-long-lived-heap-cut, because Operator: lym is a lightweight CLI and must not use this much memory; the findings ask for profiles and cuts, not another wait

## T3 stale-five-hour-window-shown

- 12-19 20:36 board-write by operator: removed T3 stale-five-hour-window-shown
- 12-19 20:25 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 20:25 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 20:25 settle by arbiter: circling accept: Code-Bouncer round 1, because Arbiter ruling on F1: keep mergeUsage's drop of a lacked window once its reset is at or before the reading's latest ReadAt. The Scope aims that the pick and fallback cap never weigh a stale five-hour figure; a window whose reset is still ahead is at most five hours old and not stale, and the board entry's Where to look names that a missing window has more than one cause (a not-yet-started window, an unreadable one), so dropping a running figure on one lacking reading would lose a real figure. F2-F6 fixed by the round's fixer; no BLOCKING finding, live gate not red.
- 12-19 19:44 run-start by ly:DOBBY: started the run's first pass
- 12-19 19:43 board-write by ly:triage: changed T3 stale-five-hour-window-shown: released, status draft → none, because release of the darn task made from B1: no feature label, no operator hold
- 12-19 19:43 board-write by ly:triage: changed T3 stale-five-hour-window-shown: body, handle B1 → T3, kind note → task, labels, profile none → light, recipe none → darn, status none → draft, touches, because B1 alone: a bug note becomes a darn task of profile light (lym board entry-types)
- 12-19 19:43 board-write by ly:orch: created B1 stale-five-hour-window-shown (note), because The operator says B has no five-hour window any more; lym still weighs a stale one

## land-notice-missing-on-landing

- 12-19 20:33 run-start by ly:DOBBY: started the run's first pass
- 12-19 20:28 board-write by ly:orch: changed T2 land-notice-missing-on-landing: depends_on, because Deps audit: shares no path with dobby-pass-wave-followup-a0c69b and needs nothing it makes
- 12-19 19:46 board-write by ly:orch: changed T2 land-notice-missing-on-landing: body, because Cause found: the shipped orch_wake_batched default batches landing
- 12-19 18:48 board-write by ly:orch: changed T2 land-notice-missing-on-landing: body, brief, title, because Correct the bug note: the notice was delayed by batching, not lost
- 12-19 18:33 board-write by ly:triage: changed T2 land-notice-missing-on-landing: released, status draft → none, because release of the triaged bug task: no feature label and no operator hold
- 12-19 18:32 board-write by ly:triage: changed T2 land-notice-missing-on-landing: depends_on, because the waits the triage line names for the note; lym-idle-process-memory also touches internal/beamcli
- 12-19 18:32 board-write by ly:triage: changed T2 land-notice-missing-on-landing: handle B1 → T2, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because triage of the lone note B1: a bug becomes a darn task, profile light for an ordinary fix
- 12-19 18:32 board-write by ly:orch: created B1 land-notice-missing-on-landing (note), because A lym bug goes on the board; the operator relied on this notice

## U1 step-test-cut-gate-repo-f9c01ed5

- 12-19 20:17 board-write by ly:orch: changed U1 step-test-cut-gate-repo-f9c01ed5: status none → done, because Not needed: the release reached septim by deploy at 21:05 and the run moved on
- 12-19 20:05 board-write by ly:triage: changed U1 step-test-cut-gate-repo-f9c01ed5: triage_skip, because U1 is type user, which board entry-types never makes a task, and its step waits on the operator and the machine septim

## wait-process-live-after-figures

- 12-19 20:16 settle by ly:RELAY: relayed ly:orch's answer to question #10353 to ly:wait-process-live-after-figures:darn, because the orch answered the forward of the question
- 12-19 20:16 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 20:16 settle by ly:orch: decision add: Measure the new image now and again at the run's end, because The orch never restarts the dobby for a measurement, and a run never waits for a quiet or aged machine; two snapshots with ages show the growth the run can see, and the pusher already shows it.
- 12-19 20:16 settle by ly:RELAY: handed question #10353 on to ly:orch, because the answerer escalated: The records do not answer it. Option (1) restarts the beam dobby and waits for other runs to start on the new binary, which needs a view across runs and goes beyond the read-only measurement in the Scope line of the board entry and decision record ('Once both changes are installed, read the anonymous memory (/proc/<pid>/smaps_rollup) of a waiting loom step, the dobby and the pusher, and of all of one Go-driven run's processes'). Option (2) does not clearly meet the Problem line ('The heap a process grows while it works was not measured after the change'), since the processes on the new image are minutes old. Neither record states a minimum process age, a restart, or whether early figures are acceptable, so the choice is open. For the orch to decide: whether the dobby is restarted (or has since restarted), and whether the run waits for grown processes (the asker suggests at least an hour of work) or reports early figures with ages named. The asker's reported state: binary 2cf93d863 installed at 21:12:55, and the dobby and other runs' loom steps still on the old image.
- 12-19 20:16 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 20:15 settle by ly:RELAY: started an answerer for question #10353 from ly:wait-process-live-after-figures:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 20:12 run-start by ly:DOBBY: started the run's first pass
- 12-19 19:24 board-write by ly:orch: changed T8 wait-process-live-after-figures: released, status draft → none, because Release; its depends_on holds lym-wait-process-fold
- 12-19 19:24 board-write by ly:orch: changed T8 wait-process-live-after-figures: profile none → research, recipe none → darn, because Triage option 1: darn research task after lym-wait-process-fold; deploy follows its landing
- 12-19 19:24 board-write by ly:orch: changed T8 wait-process-live-after-figures: handle R2 → T8, kind note → task, status none → draft
- 12-19 19:24 board-write by ly:orch: changed R2 wait-process-live-after-figures: handle E4 → R2, labels, because Triage option 1: a measurement with a committed report is research

## lym-wait-process-fold

- 12-19 20:07 settle by ly:RELAY: relayed the answerer's answer to question #10334 to ly:lym-wait-process-fold:describe, because the answerer answered within the run's records
- 12-19 20:06 settle by ly:RELAY: started an answerer for question #10334 from ly:lym-wait-process-fold:describe, because an answerer reads the run's records before its question reaches the orch
- 12-19 19:15 settle by ly:RELAY: relayed ly:orch's answer to question #10304 to ly:lym-wait-process-fold:darn, because the orch answered the forward of the question
- 12-19 19:14 settle by ly:orch: decision add: Start-floor heap scope and calls A to C, because Grown heap needs live runs on an installed binary, which a run cannot take; the start floor and the process fold are what this change moves.
- 12-19 19:14 settle by ly:RELAY: handed question #10304 on to ly:orch, because the answerer escalated: The question asks for a design choice the record leaves open, and in part narrows the stated scope. Scope item 3 of the board entry and the decision record says: "Heap-profile every long-lived process kind, `gate` kinds included, from a test, and state the figures and a per-run total before and after in the change description." The goal is "a few MB per waiting process and tens of MB per run." The writer proposes that the test measure only each kind's start floor, not the heap a waiting loom step, the dobby or the pusher grows while working, that the per-run total be process count times start figures with the earlier live before table beside it, and that the live after figures of grown processes become a board note instead of part of the change description. Nothing in the entry or the record allows or refuses that limit: the record's Decisions, Constraints and Acceptance criteria sections are empty. The measurement calls A to C (at most 3 foreground `lym gate test --tier tier1 ./cmd/lym` calls running `TestWaitingProcesses_StartHeapStaysWithinBudget`) serve scope item 3, but the record states no call limit for them, and their use depends on whether the start-floor scope is accepted. They compare heap figures, not times, so the timed gate call host rule does not apply to them.
- 12-19 19:14 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 19:14 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 19:14 settle by ly:RELAY: batched the held-turn notice #10305 of ly:lym-wait-process-fold:darn, because an answerer works on its question #10304
- 12-19 19:13 settle by ly:RELAY: started an answerer for question #10304 from ly:lym-wait-process-fold:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 19:02 run-start by ly:DOBBY: started the run's first pass
- 12-19 18:56 board-write by ly:orch: changed T7 lym-wait-process-fold: released, status draft → none, because Release the follow-up at full auto
- 12-19 18:56 board-write by ly:orch: created T7 lym-wait-process-fold (task), because Follow-up of lym-idle-process-memory round 2 findings F1 and F2; the operator wants lym light on memory

## T1 test-cut-shuttle

- 12-19 20:05 board-write by operator: removed T1 test-cut-shuttle
- 12-19 19:50 settle by ly:RELAY: dropped the run-watch item of test-cut-shuttle, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-19 19:50 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 19:50 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-2
- 12-19 19:50 settle by arbiter: circling accept: Code-Bouncer round 1, because Arbiter ruling F4: keep the !windows constraint on hookcmd_integration_test.go and accept the lost Windows compile of the env-file and status-line rows; every rule still sits in a row that runs on every host (the windows-rendered env-file rows take goos as a row parameter), card 13 and the plan review chose the constraint, and PATTERN-test-speed allows the platform term. The ruling leaves no fixer work, the round has no open BLOCKING finding and its live gate is not red.
- 12-19 18:29 settle by ly:orch: hold lift, because testtiming-redundancy-memory landed as dea5cc256; the redundancy measurement is bounded now
- 12-19 17:44 settle by ly:orch: hold: Waits for testtiming-redundancy-memory to land: its testtiming -redundancy calls hung Neve on 2026-12-19
- 12-19 17:44 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 17:40 settle by piecer: the piecer settled the run-notice driver-dead|running|1797692281890052943 with respawn, because The dobby stop said the driver strand was dead while test-cut-shuttle ran at Weave (step 17 of 23). I ran `lym loom start`, which returned ok with driver go, and status now shows a new trace id with the run still running at Weave, so the driver is back and stepping.
- 12-19 16:42 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 15:17 board-write by operator: replaced the decision record of T1 test-cut-shuttle
- 12-19 15:17 settle by ly:orch: decision add: The redundancy report runs per task with tier tags into its own scratch file, because With integration,tmux tierSelection judges tier0 alone, so every tier1 test lands in no coverage; tier tags are refused by the committed report's tags header, and ten concurrent test-cut runs splicing docs/benchmarks/test-redundancy.md would conflict at landing.
- 12-19 15:17 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 14:59 board-write by operator: replaced the decision record of T1 test-cut-shuttle
- 12-19 14:59 settle by ly:orch: decision add: Round-2 findings F1 and F2 are taken as the review wrote them, because The segment is accepted at its hard cap with these two MEDIUM findings open; recording them here makes the plan carry the review's fixes instead of losing them.
- 12-19 14:57 board-write by operator: changed T1 test-cut-shuttle: discussed, record_body_sha256
- 12-19 14:57 settle by arbiter: driver spawn at awaiting of Discussion-Bouncer: arbiter spawned, to attempt-1
- 12-19 14:57 settle by arbiter: circling accept: Discussion-Bouncer round 2
- 12-19 14:21 board-write by ly:orch: changed T1 test-cut-shuttle: profile none → light
- 12-19 14:19 run-start by ly:DOBBY: started the run's first pass
- 12-19 14:19 board-write by ly:orch: changed T1 test-cut-shuttle: released, status draft → none, because Operator's go-ahead 2026-12-19: ten parallel tapestry test cuts.
- 12-19 14:19 board-write by ly:orch: changed T1 test-cut-shuttle: body, recipe darn → tapestry, title
- 12-19 14:11 board-write by ly:orch: created T1 test-cut-shuttle (task)

## F1 test-cut-rank-by-cost-decisions

- 12-19 20:01 board-write by ly:orch: removed F1 test-cut-rank-by-cost-decisions, because Decided: pilot filed as T13; hubforge stays out of the further wave; shellguard, tmuxrec, machinecost, unusedimports and lymcwd stay out; wave-one packages are re-ranked after they land.

## P2 gate-speed

- 12-19 19:49 board-write by ly:orch: removed P2 gate-speed, because Operator: P2 gate-speed is done; it has no open or done members
- 12-19 15:14 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-19 13:13 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row

## T13 test-cut-rank-by-cost

- 12-19 19:47 board-write by ly:orch: changed T13 test-cut-rank-by-cost: run_settings, because Its landing starts the pilot, so it must wake the orch
- 12-19 19:45 run-start by ly:DOBBY: started the run's first pass
- 12-19 19:45 board-write by ly:orch: changed T13 test-cut-rank-by-cost: released
- 12-19 19:45 board-write by ly:orch: changed T13 test-cut-rank-by-cost: body, depends_on, because Operator wants many runs tonight; rank now and leave out the packages wave one holds
- 12-19 19:45 board-write by ly:orch: changed T13 test-cut-rank-by-cost: released, status draft → none, because Operator agreed to the research, pilot, then wide wave chain
- 12-19 19:45 board-write by ly:orch: changed T13 test-cut-rank-by-cost: body, because Operator: many runs at once, aiming at about 95 percent quota by the next morning

## U1 test-cut-second-wave

- 12-19 19:37 board-write by ly:orch: changed U1 test-cut-second-wave: body, because Operator: few broad tests over many narrow ones still holds; time only orders the work
- 12-19 19:37 board-write by ly:orch: changed U1 test-cut-second-wave: body, because Operator chose to let wave one finish and aim a second wave at gate time
- 12-19 15:54 board-write by ly:triage: changed U1 test-cut-second-wave: triage_skip, because Note test-cut-second-wave: lym board entry-types says a user note is never a task, and it needs a decision on test-cut-shuttle's result.
- 12-19 15:53 board-write by ly:orch: changed U1 test-cut-second-wave: depends_on
- 12-19 15:53 board-write by ly:orch: created U1 test-cut-second-wave (note)

## test-cut-landing-fabric

- 12-19 19:32 settle by ly:RELAY: dropped the run-watch item of test-cut-landing-fabric, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-19 19:32 settle by arbiter: driver restep at awaiting of Plan-Bouncer: arbiter resume
- 12-19 19:32 settle by arbiter: driver spawn at awaiting of Plan-Bouncer: arbiter spawned, to attempt-3
- 12-19 19:32 settle by arbiter: circling accept: Plan-Bouncer round 2, because Plan round 2 at the hard cap holds no open BLOCKING finding: the verifier closed F15 (core-cannot-reach-names-in-moved-texts). The one open key, F16 (gitrepo-cards-overlap-7fb00112a, MEDIUM, design-wrong), is answered by the round 2 fix in place, checked against the code: card 23 step 3 keeps newBareRemote, newRepoWithRemote and cloneFromBare as bindings to rig members, so the call lines 7fb00112a rewrites or sits beside in TestOwnBranchPlumbing (ownbranch_integration_test.go:287-292) and TestPush stay byte for byte. The commit's other hunks lie in push_test.go's import block, which the card leaves alone, and push_destination_integration_test.go:141-160, five lines past the publishedClone call at 133 that the card changes. branchSHA is kept. The review's unraised card 21 step 3 gap is recorded as an arbiter decision.
- 12-19 19:32 board-write by operator: replaced the decision record of T16 test-cut-landing-fabric
- 12-19 19:32 settle by arbiter: decision add: Card 21 (21-pairteardown-cut) step 3 deletes a fakeSubstrates test only once a row or the flow holds its rule, because The board entry's Done when says no rule is left untested and each sits in a table row or a kept flow, and its Method deletes only the narrow tests the rows and flows cover. The plan review's round 2 found that card 21 step 3 deletes these two tests unconditionally while card 15 moves no choice of theirs beyond settledForSessionDown and card 16's flow has neither step.
- 12-19 19:09 board-write by operator: replaced the decision record of T16 test-cut-landing-fabric
- 12-19 19:09 settle by ly:orch: decision add: F11: no second redundancy run, because Each redundancy run is costly in time and memory, and the kept rows and flows already carry the proof.
- 12-19 19:09 board-write by operator: replaced the decision record of T16 test-cut-landing-fabric
- 12-19 19:09 settle by ly:orch: decision add: F10: per-file accounting at run time, because Deletion goes per package from the report, never one card per test; the cards cannot list tests before the report runs.
- 12-19 19:08 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 18:30 board-write by operator: changed T16 test-cut-landing-fabric: discussed, record_body_sha256
- 12-19 18:30 settle by ly:RELAY: dropped the run-watch item of test-cut-landing-fabric, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-19 18:30 settle by arbiter: driver restep at awaiting of Discussion-Bouncer: arbiter resume
- 12-19 18:30 settle by arbiter: driver spawn at awaiting of Discussion-Bouncer: arbiter spawned, to attempt-2
- 12-19 18:29 settle by arbiter: circling accept: Discussion-Bouncer round 2, because Hard-cap round 2 holds no open BLOCKING finding (F14 closed by the verifier). The two open MEDIUM keys are answered by the round 2 fix in place, checked against the code: F15 (D8 now raises on the first card that raises the test count by top-level test or subtest call, and raises internal/landingcore by import path, which baselineraise.go requires); F16 (D4 now keeps fakeSubstrates only for TestTeardown_CallSequence and TestEndForCancel, which assert the close order through closePRs, and names recordingParentMerger, the git closures and fakeVerifyTree under the files that build them).
- 12-19 18:17 settle by ly:RELAY: dropped the run-watch item of test-cut-landing-fabric, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-19 18:17 settle by arbiter: driver restep at awaiting of Discussion-Bouncer: arbiter resume
- 12-19 18:17 settle by arbiter: driver spawn at awaiting of Discussion-Bouncer: arbiter spawned, to attempt-1
- 12-19 18:17 settle by arbiter: circling continue: Discussion-Bouncer round 1
- 12-19 18:17 settle by arbiter: decision add: D9's redundancy runs go ahead serially with no wait (F9), because The record's open risk asked whether D9's runs wait for that fix. It has since landed and its entry is gone from the board, so there is nothing left to wait for and no depends_on to set. D9 already decides the serial order and puts one large run's growth on that bug. The runs here are of landingshed, pairteardown, fabriccli, fabriccore, fabricengine and gitrepo, each one alone, never the loomcli run that grew.
- 12-19 18:17 settle by arbiter: decision add: D3's push-destination moves stand over the landed push tracking writes (F3), because The record's open risk asked whether to wait for that run or drop the move. The run has since landed, so there is nothing left to wait for and no depends_on to set: its entry is gone from the board. D3 already decides the move, and the board entry's method and touches list ask for it in internal/gitrepo. Dropping it would narrow D3 for an overlap that no longer exists.
- 12-19 17:43 run-start by ly:DOBBY: started the run's first pass
- 12-19 15:18 board-write by ly:orch: changed T16 test-cut-landing-fabric: body
- 12-19 14:59 board-write by ly:orch: changed T16 test-cut-landing-fabric: body
- 12-19 14:22 board-write by ly:orch: changed T16 test-cut-landing-fabric: profile none → light
- 12-19 14:21 board-write by ly:orch: changed T16 test-cut-landing-fabric: released, status draft → none, because Operator's go-ahead 2026-12-19: ten parallel tapestry test cuts.
- 12-19 14:20 board-write by ly:orch: changed T16 test-cut-landing-fabric: depends_on
- 12-19 14:20 board-write by ly:orch: created T16 test-cut-landing-fabric (task)

## lym-idle-process-memory

- 12-19 19:04 landing by ly:DOBBY: lym-idle-process-memory: landed as 5b909d441284
- 12-19 18:56 settle by ly:orch: resume, because Round 2 accepted at the hard cap; F1 and F2 ruled outside and moved to lym-wait-process-fold
- 12-19 18:56 settle by ly:orch: circling accept: Code-Bouncer round 2
- 12-19 18:56 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 18:55 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 18:55 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 18:55 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 18:55 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-2
- 12-19 18:51 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 18:51 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 18:50 settle by arbiter: circling continue: Code-Bouncer round 1, because Budget escalation, round 1, below the hard cap. Open BLOCKING ledger entries goal-waiting-process-fixes-unbuilt (F1) and goal-profiles-and-before-after-figures-missing (F2); only F1 is deferred, so the accept is closed and the continue is open; per the arbiter's budget rule the segment continues for one more round. No rulings: the cause is budget, not decision.
- 12-19 18:46 settle by ly:RELAY: relayed ly:orch's answer to question #10285 to ly:lym-idle-process-memory:code-burler-fix, because the orch answered the forward of the question
- 12-19 18:43 settle by ly:RELAY: handed question #10285 on to ly:orch, because the answerer escalated: Neither the board entry of lym-idle-process-memory nor its decision record states anything about the farm host septim, its lym build or the gate host, and the run has no plan. The fix the asker names is either updating septim with the peer setup script from a shell outside lym (a step needing the operator's terminal) or setting the gate host to this machine (a config change the run's records do not grant, and it concerns the hub beyond this run). The asker reports that a tier0 verify step was refused because septim runs lym build 8989ffc8c7a7, the hub runs d99d7cde19f6 and this machine holds no verified release, with no test failing (.lym/verify/verify-5.log). The orch or operator needs to update septim or move the gate host, then reply to the asker so the gate is re-run. No operator_step is given because the question names no exact command; the peer setup script is the one `lym peer start` writes and prints on the peer (internal/langtable/langtable.go, the comment on SystemPackages).
- 12-19 18:43 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 18:43 settle by ly:RELAY: started an answerer for question #10285 from ly:lym-idle-process-memory:code-burler-fix, because an answerer reads the run's records before its question reaches the orch
- 12-19 18:11 run-start by ly:DOBBY: started the run's first pass
- 12-19 17:51 board-write by ly:orch: changed T8 lym-idle-process-memory: profile light → solid, because Wide change across process kinds
- 12-19 17:51 board-write by ly:orch: changed T8 lym-idle-process-memory: body, brief, labels, title, touches, because Operator: lym must not use this much memory; it is a lightweight CLI without graphics
- 12-19 17:50 board-write by ly:orch: changed T8 lym-idle-process-memory: released, status draft → none, because Operator: lym using 10 GB is absurd; full auto
- 12-19 17:50 board-write by ly:orch: created T8 lym-idle-process-memory (task), because lym used about 10 GB on Neve on 2026-12-19 and helped push the machine into swap

## testtiming-redundancy-capped

- 12-19 18:45 landing by ly:DOBBY: testtiming-redundancy-capped: landed as cb51aebd6a23
- 12-19 18:45 board-write by operator: removed T7 testtiming-redundancy-capped
- 12-19 18:42 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 18:42 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 18:34 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 18:34 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-2
- 12-19 18:34 settle by arbiter: circling accept: Code-Bouncer round 2, because Arbiter ruling on F1 (carrying round 1's F2): option (a) stands, as arbiter ruling arbiter-r1-602679 already recorded and the round-2 review confirms in the code; on a Linux host that cannot cap a scope the per-process data-segment limit from internal/proc is Goal item 2's cap there, the same cap the child test already gets, and no tree-wide cap is built. The ruling leaves no fixer work. Round 2 is at the hard cap with no open BLOCKING finding, a converged judge verdict and no red live gate, so the round is accepted.
- 12-19 18:29 settle by ly:RELAY: dropped the run-watch item of testtiming-redundancy-capped, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-19 18:29 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 18:29 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 18:28 settle by arbiter: circling continue: Code-Bouncer round 1, because Arbiter ruling on F2: the per-process data-segment limit on a Linux host that cannot cap a scope is Goal item 2's cap there, since item 1 asks for the parent to be capped as the child test already is, through the same internal/proc cap, which on such a host is that limit; a tree-wide cap without a scope is a new means outside the entry's touches and unverified on a farm host. The ruling leaves no fixer work, as round 1's F3 fix already states the weaker bound. Continue, not accept, because the judge's verdict was CONTINUE over F4 (MEDIUM design) and the fixer's F1 and F4 changes (RunMemoryCappedVia, signal forwarding, Pdeathsig with a locked thread) are unreviewed; round 2's focus covers them.
- 12-19 18:13 settle by ly:RELAY: relayed ly:orch's answer to question #10266 to ly:testtiming-redundancy-capped:darn, because the orch answered the forward of the question
- 12-19 18:13 settle by ly:orch: decision add: Peak RSS left unmeasured, because A loomcli redundancy run is what hung Neve; the agent shell refuses go run ./cmd/testtiming, and a before checkout outside the worktree needs a cross-run view the run lacks.
- 12-19 18:13 settle by ly:RELAY: handed question #10266 on to ly:orch, because the answerer escalated: Two "hand the question on" cases hold. First, the entry asks: "Measure the peak RSS of a loomcli redundancy run before and after, and state both in the change description." The before figure needs a checkout of another commit (dea5cc256) outside the run's worktree, which needs a view across runs. Second, the records state the measurement but no way for an agent session to run it, and no limits: docs/benchmarks/test-suite-timing.md line 396 of the run's worktree says `go run ./cmd/testtiming` is refused to an agent's session. The decision record has no Decisions, Constraints or Added after Discussion entry, and the run has no plan. Recording the figures as unmeasured would drop something the entry asks for, so it does not follow from the records and is not settled here. For the orch to choose: provide the before checkout and a permitted way to run both measurements (or have the operator run them), or allow the run to hand off with both figures named as unmeasured and a Check by hand step.
- 12-19 18:13 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 18:13 settle by ly:RELAY: started an answerer for question #10266 from ly:testtiming-redundancy-capped:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 18:07 run-start by ly:DOBBY: started the run's first pass
- 12-19 17:47 board-write by ly:orch: changed T7 testtiming-redundancy-capped: released, status draft → none, because Operator asked for the thorough fix in parallel
- 12-19 17:47 board-write by ly:orch: changed T7 testtiming-redundancy-capped: depends_on, because Same files; it builds on the quick fix
- 12-19 17:47 board-write by ly:orch: created T7 testtiming-redundancy-capped (task), because Operator: quick fix first, the thorough fix in parallel

## release-gate-farm-deadlock

- 12-19 18:43 run-start by ly:DOBBY: started the run's first pass
- 12-19 18:43 board-write by ly:orch: changed T3 release-gate-farm-deadlock: released, status draft → none
- 12-19 18:43 board-write by ly:orch: created T3 release-gate-farm-deadlock (task), because A lym bug goes on the board; it blocks every deploy under gate_host farm

## test-cut-shed

- 12-19 18:32 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 18:32 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 18:32 settle by ly:orch: resume, because Hold lifted after testtiming-redundancy-memory landed; Weave was interrupted by the reboot
- 12-19 18:32 settle by ly:orch: hold lift, because testtiming-redundancy-memory landed as dea5cc256; the redundancy measurement is bounded now
- 12-19 18:31 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 17:47 settle by ly:orch: hold: Waits for testtiming-redundancy-memory to land: its testtiming -redundancy calls hung Neve on 2026-12-19
- 12-19 17:46 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 17:40 knock-off by ly:DOBBY: knock-off test-cut-shed Weave/20261219T174019.474832030Z-4: failed at Weave, class unnamed, halt 3 at this row; lym settled what its bounds allow and handed the halt back; waiting: shedverbs: step Weave interrupted (loop-exited); way forward: read loop.trace_copy and loop.stderr_path, apply the interrupted rule under loop.interrupt_policy, then re-run lym shed step test-cut-shed; way forward: reply here with how to settle it
- 12-19 17:32 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 17:32 settle by ly:orch: resume
- 12-19 17:31 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 17:31 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 17:31 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 17:31 settle by arbiter: driver spawn at blocked of Weave: arbiter spawned, to attempt-2
- 12-19 15:34 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 15:30 settle by ly:RELAY: relayed ly:orch's answer to question #10101 to ly:test-cut-shed:plan, because the orch answered the forward of the question
- 12-19 15:30 board-write by operator: replaced the decision record of T15 test-cut-shed
- 12-19 15:30 settle by ly:orch: decision add: Shedengine tier1 rows share a hub only when they touch their own pair alone, because Rows whose asserted state keys on the one prime cannot share it; resetting the prime between rows is untested and would add code to save a few hubs, while D6's cap still bounds the cost.
- 12-19 15:30 settle by ly:RELAY: handed question #10101 on to ly:orch, because the answerer escalated: The records do not settle this: it relaxes D4's words "the three takeover tests D5 keeps, over one shared real hub" (the shedengine bullet), and no contradiction forces that, so it is a choice the record leaves open and I am in doubt. Checked in internal/shedengine/takeoverrun_integration_test.go: the asker is right that the rows do not share a hub as written, since each primeAhead row pushes the prime's records and leaves its takeover and commits there. A shared hub still looks possible if each sequential prime row first resets the prime's records worktree and its origin branch to a base tip and uses run slugs of its own; that is untested. So the orch chooses between that reset and a hub per prime row, within D6 ("each package's tier1 git calls and processes after the cut are at most its figures before"). Two faults in the proposed wording, if it is recorded: TestTakeOverRun_KeepsTheStatusFileBytes has no subtests and does commit and push the prime's records (lines 682-706), so it belongs with the rows that move them; and D4 asks only for "one replay-finalize flow", so a hub per TestReplayFinalizeCheck row departs from plan card 15 (15-shedengine-hub-flows.md, "TestReplayFinalizeCheck builds one hub"), not from D4. Card 15 also already reads "one shared real hub each", one hub per kept test rather than D4's one hub.
- 12-19 15:30 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 15:29 settle by ly:RELAY: started an answerer for question #10101 from ly:test-cut-shed:plan, because an answerer reads the run's records before its question reaches the orch
- 12-19 15:18 board-write by operator: replaced the decision record of T15 test-cut-shed
- 12-19 15:18 settle by ly:orch: decision add: The redundancy report runs per task with tier tags into its own scratch file, because With integration,tmux tierSelection judges tier0 alone, so every tier1 test lands in no coverage; tier tags are refused by the committed report's tags header, and ten concurrent test-cut runs splicing docs/benchmarks/test-redundancy.md would conflict at landing.
- 12-19 15:03 board-write by operator: changed T15 test-cut-shed: discussed, record_body_sha256
- 12-19 15:03 settle by arbiter: driver restep at awaiting of Discussion-Bouncer: arbiter resume
- 12-19 15:03 settle by arbiter: driver spawn at awaiting of Discussion-Bouncer: arbiter spawned, to attempt-1
- 12-19 15:02 settle by arbiter: circling accept: Discussion-Bouncer round 2
- 12-19 14:58 settle by ly:orch: decision add: Deletion goes by the redundancy report, one card per package, because The operator's call (2026-12-19): deleting tests is mechanical once a tool names the redundant ones, and per-test cards spend planner quota on work that needs no design.
- 12-19 14:29 run-start by ly:DOBBY: started the run's first pass
- 12-19 14:22 board-write by ly:orch: changed T15 test-cut-shed: depends_on
- 12-19 14:22 board-write by ly:orch: changed T15 test-cut-shed: profile none → light
- 12-19 14:20 board-write by ly:orch: changed T15 test-cut-shed: released, status draft → none, because Operator's go-ahead 2026-12-19: ten parallel tapestry test cuts.
- 12-19 14:20 board-write by ly:orch: changed T15 test-cut-shed: depends_on
- 12-19 14:20 board-write by ly:orch: created T15 test-cut-shed (task)

## test-cut-dobby-batten

- 12-19 18:31 settle by ly:orch: hold lift, because testtiming-redundancy-memory landed as dea5cc256; the redundancy measurement is bounded now
- 12-19 17:46 settle by ly:orch: hold: Waits for testtiming-redundancy-memory to land: its testtiming -redundancy calls hung Neve on 2026-12-19
- 12-19 17:46 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-notice item with its orch instruction, because the orch verdict of the item's kind
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 15:39 board-write by operator: replaced the decision record of T12 test-cut-dobby-batten
- 12-19 15:39 settle by ly:orch: decision add: A wired tier0 test that alone holds a rule moves into the flow or a row, because Extending an existing table or flow before keeping or adding a test func is the cut's method and the rule test-growth-guard writes down.
- 12-19 15:39 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 15:18 board-write by operator: replaced the decision record of T12 test-cut-dobby-batten
- 12-19 15:18 settle by ly:orch: decision add: The redundancy report runs per task with tier tags into its own scratch file, because With integration,tmux tierSelection judges tier0 alone, so every tier1 test lands in no coverage; tier tags are refused by the committed report's tags header, and ten concurrent test-cut runs splicing docs/benchmarks/test-redundancy.md would conflict at landing.
- 12-19 14:58 board-write by operator: replaced the decision record of T12 test-cut-dobby-batten
- 12-19 14:57 board-write by operator: changed T12 test-cut-dobby-batten: discussed, record_body_sha256
- 12-19 14:22 run-start by ly:DOBBY: started the run's first pass
- 12-19 14:22 board-write by ly:orch: changed T12 test-cut-dobby-batten: depends_on
- 12-19 14:22 board-write by ly:orch: changed T12 test-cut-dobby-batten: profile none → light
- 12-19 14:20 board-write by ly:orch: changed T12 test-cut-dobby-batten: released, status draft → none, because Operator's go-ahead 2026-12-19: ten parallel tapestry test cuts.
- 12-19 14:20 board-write by ly:orch: changed T12 test-cut-dobby-batten: depends_on
- 12-19 14:20 board-write by ly:orch: created T12 test-cut-dobby-batten (task)

## deploy-race-two-landings

- 12-19 18:13 landing by ly:DOBBY: deploy-race-two-landings: landed as 8f03d951340a
- 12-19 18:13 board-write by operator: removed T3 deploy-race-two-landings
- 12-19 17:04 board-write by ly:triage: changed T3 deploy-race-two-landings: released, status draft → none, because triage of note deploy-race-two-landings: the made task carries no feature label and no operator hold
- 12-19 17:04 board-write by ly:triage: changed T3 deploy-race-two-landings: depends_on, because the triage line names this wait for note deploy-race-two-landings
- 12-19 17:04 board-write by ly:triage: changed T3 deploy-race-two-landings: handle B1 → T3, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because triage of note deploy-race-two-landings: a bug note becomes a darn task; solid since it changes release signing
- 12-19 17:03 board-write by ly:orch: created B1 deploy-race-two-landings (note)

## testtiming-redundancy-memory

- 12-19 18:08 landing by ly:DOBBY: testtiming-redundancy-memory: landed as dea5cc2561e9
- 12-19 17:50 settle by ly:RELAY: relayed ly:orch's answer to question #10252 to ly:testtiming-redundancy-memory:darn, because the orch answered the forward of the question
- 12-19 17:50 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 17:50 settle by ly:orch: decision add: Keep the module-wide column with compact block indices, because The column is a documented safety signal for prunes; compact indices cost a few hundred KB per test against about 25 MB now, which removes the runaway that hung Neve.
- 12-19 17:50 settle by ly:RELAY: handed question #10252 on to ly:orch, because the answerer escalated: The question asks a design choice the record leaves open. Scope point 1 (decision-record.md line 16, same as the board entry) says to keep per test run only the covered positions of the measured package's blocks, "so memory grows with the package's own blocks, not the module's". Neither the entry nor the record mentions the "Contained module-wide" column, its removal or an exception for it, and the record holds no decision and no "Added after Discussion" entry. The column is documented in pattern/PATTERN-test-speed.md (lines 456-457), filled by judgePackage in cmd/testtiming/redundancy.go through moduleContained, and pinned in cmd/testtiming/redundancy_test.go. Option (a) drops that documented report column, which the entry does not ask for. Option (b) keeps it, but memory then grows with each test's module-wide covered blocks, which departs from the wording of point 1. The asker recommends (b); its size figures (a few hundred KB against ~25 MB per test) were not verified here.
- 12-19 17:50 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 17:49 settle by ly:RELAY: started an answerer for question #10252 from ly:testtiming-redundancy-memory:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 17:47 run-start by ly:DOBBY: started the run's first pass
- 12-19 17:45 board-write by ly:orch: changed T6 testtiming-redundancy-memory: body, profile solid → speed, because Operator: solid takes too long; cut scope to the root cause and a one-at-a-time lock
- 12-19 17:43 board-write by ly:orch: changed T6 testtiming-redundancy-memory: body, because Operator: the same runaway can start on Septim
- 12-19 17:43 board-write by ly:orch: changed T6 testtiming-redundancy-memory: released, because It must land before the test-cut runs resume
- 12-19 17:43 board-write by ly:orch: changed T6 testtiming-redundancy-memory: released, status draft → none, because Root cause of the Neve hang; every test-cut card runs this tool
- 12-19 17:43 board-write by ly:orch: created T6 testtiming-redundancy-memory (task), because Neve hung at 18:35 on 2026-12-19: the redundancy run parent process grows without bound and runs outside every memory cap

## fixture-pair-add-followup-603b7a

- 12-19 18:04 landing by ly:DOBBY: fixture-pair-add-followup-603b7a: landed as 7fb00112a45d
- 12-19 18:04 board-write by operator: removed T2 fixture-pair-add-followup-603b7a
- 12-19 17:56 settle by ly:RELAY: dropped the run-watch item of fixture-pair-add-followup-603b7a, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-19 17:56 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 17:56 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-2
- 12-19 17:56 settle by arbiter: circling accept: Code-Bouncer round 2, because Round 2 at the hard cap with no open BLOCKING finding (F1 closed by the verifier, commit 71985e2c0) and a live gate not red. Arbiter ruling F2: the 31-process count of the pushing pair add, against the reused 37 of the same add, meets the measurement order; the summary also gives the 19 of the non-pushing first Add and says the before figure was reused. No fixer work left.
- 12-19 17:47 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 17:47 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 17:47 settle by arbiter: circling continue: Code-Bouncer round 1
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-notice item with its orch instruction, because the orch verdict of the item's kind
- 12-19 17:14 settle by ly:RELAY: relayed the answerer's answer to question #10188 to ly:fixture-pair-add-followup-603b7a:darn, because the answerer answered within the run's records
- 12-19 17:14 settle by ly:RELAY: recorded the answerer's decision "Git-dir ref and upstream-config writes may run in process under git's lock files" on question #10188 from ly:fixture-pair-add-followup-603b7a:darn, because the run's records settle the call, so lym recorded it and the orch reads it in the batched report; it rests on: Scope: "The run widens PATTERN-gitrepo-client-boundary to allow the first push's tracking-ref and upstream-config writes in process, under git's ref lock protocol, and records that pattern change in its decision record." and "It measures a pair add's git processes before and after, and lands only if the writes keep git's own lock and reflog behaviour." Goal: "A pair add still costs 37 git processes against a bar of 24."
- 12-19 17:13 settle by ly:RELAY: started an answerer for question #10188 from ly:fixture-pair-add-followup-603b7a:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 17:00 run-start by ly:DOBBY: started the run's first pass
- 12-19 16:50 board-write by ly:orch: changed T2 fixture-pair-add-followup-603b7a: released, status draft → none
- 12-19 16:50 board-write by ly:orch: changed T2 fixture-pair-add-followup-603b7a: body
- 12-19 16:50 board-write by ly:orch: changed T2 fixture-pair-add-followup-603b7a: profile none → solid, recipe none → darn, touches
- 12-19 16:50 board-write by ly:orch: changed T2 fixture-pair-add-followup-603b7a: depends_on, handle E4 → T2, kind note → task, status none → draft
- 12-19 16:49 board-write by operator: created E4 fixture-pair-add-followup-603b7a (note)

## dobby-pass-pause-followup-ed4690

- 12-19 17:45 landing by ly:DOBBY: dobby-pass-pause-followup-ed4690: landed as 255c945f4864
- 12-19 17:40 settle by ly:RELAY: mailed ly:orch the run-notice item with its orch instruction, because the orch verdict of the item's kind
- 12-19 16:59 run-start by ly:DOBBY: started the run's first pass
- 12-19 14:46 board-write by ly:orch: changed T18 dobby-pass-pause-followup-ed4690: project none → unattended-nights
- 12-19 14:05 board-write by ly:orch: changed T18 dobby-pass-pause-followup-ed4690: depends_on
- 12-19 13:47 board-write by ly:orch: changed T18 dobby-pass-pause-followup-ed4690: depends_on
- 12-19 10:12 board-write by ly:triage: changed T18 dobby-pass-pause-followup-ed4690: released, status draft → none, because release of the triaged task: no feature label, no operator hold, waits set
- 12-19 10:12 board-write by ly:triage: changed T18 dobby-pass-pause-followup-ed4690: depends_on, because release of triaged note dobby-pass-pause-followup-ed4690: the waits its listed item names, which share its pass path
- 12-19 10:12 board-write by ly:triage: changed T18 dobby-pass-pause-followup-ed4690: handle E4 → T18, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because triage of note dobby-pass-pause-followup-ed4690 alone: an enhancement note becomes a darn task, profile solid as a change across several call paths
- 12-19 10:11 board-write by operator: created E4 dobby-pass-pause-followup-ed4690 (note)

## test-cut

- 12-19 17:30 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-19 14:20 board-write by ly:orch: changed P4 test-cut: body, title
- 12-19 14:11 board-write by ly:orch: created P4 test-cut (project)

## farm-keep-runs-on-septim

- 12-19 17:14 landing by ly:DOBBY: farm-keep-runs-on-septim: landed as 2ac5ac4ff951
- 12-19 17:12 settle by ly:RELAY: mailed ly:orch the chase item with its orch instruction, because the orch verdict of the item's kind
- 12-19 16:42 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 16:42 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 16:42 settle by arbiter: circling accept: Code-Bouncer round 1, because Arbiter rulings at the round-1 decision escalation, scope closed: F6 kept, since the bounded wait for an SSH-started farm server serves the goal's no-farm-connected churn and farmdoc.go already documents it; F7 accepted as a gap, since a farm server takes a deployed or pushed release only once its active runs end (farmserve takeInstalled, update await), so a redeploy ends no farm run without a verdict. Neither leaves fixer work; the round's one BLOCKING finding F1 is verified closed and the live gate is green.
- 12-19 15:38 run-start by ly:DOBBY: started the run's first pass
- 12-19 14:46 board-write by ly:orch: changed T4 farm-keep-runs-on-septim: project gate-speed → unattended-nights
- 12-19 14:35 board-write by ly:orch: changed T4 farm-keep-runs-on-septim: released, status draft → none, because Operator: everything that can should run on Septim.
- 12-19 14:35 board-write by ly:orch: changed T4 farm-keep-runs-on-septim: depends_on
- 12-19 14:35 board-write by ly:orch: created T4 farm-keep-runs-on-septim (task)

## fixture-pair-add-cheap

- 12-19 17:05 landing by ly:DOBBY: fixture-pair-add-cheap: landed as 09fd488225b5
- 12-19 16:49 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 16:49 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 16:48 settle by arbiter: circling accept: Code-Bouncer round 1, because Arbiter rulings: F2 accept 37 git processes per pair add as a gap against the bar of 24 (the rest needs in-process ref and config writes, filed as a follow-up note); F3 drop the push fold, since the code and records stores are two local repositories and one push sends from one object store; F4 keep the origin probes, since they run exactly when the add makes the branch, to find a branch a removed pair left on origin. F1 closed by the verifier; no BLOCKING finding left open; gates green.
- 12-19 15:51 settle by ly:RELAY: relayed the answerer's answer to question #10139 to ly:fixture-pair-add-cheap:darn, because the answerer answered within the run's records
- 12-19 15:51 settle by ly:RELAY: batched the held-turn notice #10142 of ly:fixture-pair-add-cheap:darn, because an answerer works on its question #10139
- 12-19 15:51 settle by ly:RELAY: started an answerer for question #10139 from ly:fixture-pair-add-cheap:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 15:47 run-start by ly:DOBBY: started the run's first pass
- 12-19 15:14 board-write by ly:orch: changed T8 fixture-pair-add-cheap: body, touches
- 12-19 14:05 board-write by ly:orch: changed T8 fixture-pair-add-cheap: released, status draft → none, because Production git cost found by loomcli-pair-beam-git-cut; gate speed first.
- 12-19 14:05 board-write by ly:orch: changed T8 fixture-pair-add-cheap: depends_on
- 12-19 14:05 board-write by ly:orch: created T8 fixture-pair-add-cheap (task)

## T13 cold-restore-sent-bytes

- 12-19 16:57 board-write by ly:orch: removed T13 cold-restore-sent-bytes
- 12-19 16:57 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 16:57 settle by ly:RELAY: closed the user note step-cold-restore-sent-32a623a0, because the run moved on from where its agent asked for the operator's step
- 12-19 16:57 settle by ly:orch: cancel --remove
- 12-19 16:57 board-write by operator: changed T13 cold-restore-sent-bytes: status halted · Darn-Write → draft
- 12-19 16:56 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 16:56 settle by ly:RELAY: mailed ly:orch the chase item with its orch instruction, because the orch verdict of the item's kind
- 12-19 16:46 settle by ly:RELAY: mailed ly:orch the chase item with its orch instruction, because the orch verdict of the item's kind
- 12-19 16:36 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 16:36 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 16:36 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 16:36 settle by arbiter: driver spawn at blocked of Darn-Write: arbiter spawned, to attempt-1
- 12-19 16:35 settle by tackler: driver spawn at blocked of Darn-Write: tackler spawned, to attempt-1
- 12-19 16:23 settle by ly:RELAY: relayed ly:orch's answer to question #10157 to ly:cold-restore-sent-bytes:darn, because the orch answered the forward of the question
- 12-19 16:23 settle by ly:orch: decision add: No live measurement from this run, because The operator steps (lym tenter approve on the host) and the tented sessions in other hubs are outside this run, and the operator is away until Wednesday.
- 12-19 16:23 settle by ly:RELAY: handed question #10157 on to ly:orch, because the answerer escalated: The question needs a step only the operator can take, and a view across hubs. The entry's Work section (also the decision record's Goal) says: 'The orch writes the measuring policy into each sandbox hub's `_tenter/`, and the operator approves it with `lym tenter approve` from a host shell on the machine before the run.' The records show neither step as done, and give no events file paths. They also name no one to start the tented session in each sandbox hub (lyt, cs, sbone) from outside this run. The orch needs to: write the mode: log policy into each hub's _tenter/; have the operator approve it; arrange one tented session with an empty agent cache per hub to run the restore; and send the run each hub's events file path and the session_bytes in force. The tent-policy-agent-cache entry's 'Added by the orch (2026-12-19)' section gives session_bytes 1048576 in the lym-agent fixture of tenter v0.16.0; whether that is the value in force in each hub is not confirmed by these records. The asker makes no measurement call until answered.
- 12-19 16:23 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 16:23 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 16:23 settle by ly:RELAY: filed the user note step-cold-restore-sent-32a623a0 for cold-restore-sent-bytes, because a run agent asked for a step only the operator can take, and the board holds it until the run moves on
- 12-19 16:22 settle by ly:RELAY: batched the held-turn notice #10158 of ly:cold-restore-sent-bytes:darn, because an answerer works on its question #10157
- 12-19 16:22 settle by ly:RELAY: started an answerer for question #10157 from ly:cold-restore-sent-bytes:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 16:18 run-start by ly:DOBBY: started the run's first pass
- 12-19 10:50 board-write by ly:orch: changed T13 cold-restore-sent-bytes: released, status draft → none, because Operator named R3 with the notes to take; it waits on tent-policy-agent-cache
- 12-19 10:50 board-write by ly:orch: changed T13 cold-restore-sent-bytes: recipe none → darn, touches, because Operator named R3 with the notes to take; a research note becomes a task
- 12-19 10:50 board-write by ly:orch: changed T13 cold-restore-sent-bytes: handle R3 → T13, kind note → task, status none → draft

## R1 cold-restore-measure

- 12-19 16:56 board-write by ly:orch: created R1 cold-restore-measure (note)

## U3 cold-restore-measure-setup

- 12-19 16:39 board-write by ly:orch: removed U3 cold-restore-measure-setup
- 12-19 16:37 board-write by ly:triage: changed U3 cold-restore-measure-setup: triage_skip, because cold-restore-measure-setup: lym board entry-types says a user note never becomes a task, and it needs operator input
- 12-19 16:36 board-write by ly:orch: created U3 cold-restore-measure-setup (note)

## tent-policy-agent-cache

- 12-19 16:27 landing by ly:DOBBY: tent-policy-agent-cache: landed as 7817994d61d0
- 12-19 15:43 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 14:50 settle by ly:RELAY: dropped the run-watch item of tent-policy-agent-cache, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-19 14:50 settle by arbiter: driver restep at awaiting of Plan-Bouncer: arbiter resume
- 12-19 14:50 settle by arbiter: driver spawn at awaiting of Plan-Bouncer: arbiter spawned, to attempt-2
- 12-19 14:50 settle by arbiter: circling continue: Plan-Bouncer round 3, its segment's extra round past the hard cap granted, because F10 (hand-written-tenter-refusal-in-test) is one mechanical fixer round from closing: the decision record's entry 'Card 3's missing-layer rows inject an opaque error, not tenter's text' settles it and the round 3 review states the full card 3 edit; no fixer ran in round 3 because F10 is decision-class, so it is ruled in scope here. The card 4 configengine.Set edit is recorded as an arbiter decision for the same round.
- 12-19 14:50 board-write by operator: replaced the decision record of T6 tent-policy-agent-cache
- 12-19 14:50 settle by arbiter: decision add: Card 4's tests write the gate config through configengine.Set, because PATTERN-test-stand-ins says a test never hand-writes another module's config, and a config file of another module is written by configengine.Set over that module's template; configengine.Set needs the base directory <bolt>/_lym to exist. The round 3 plan review reported card 4's hand-written gate config as a violation it could not raise under its incremental rule.
- 12-19 14:48 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 14:44 settle by arbiter: driver restep at awaiting of Plan-Bouncer: arbiter resume
- 12-19 14:44 settle by arbiter: driver spawn at awaiting of Plan-Bouncer: arbiter spawned, to attempt-1
- 12-19 14:44 settle by arbiter: circling continue: Plan-Bouncer round 2
- 12-19 14:43 board-write by operator: replaced the decision record of T6 tent-policy-agent-cache
- 12-19 14:43 settle by ly:orch: decision add: Card 3's missing-layer rows inject an opaque error, not tenter's text, because The rows test lym's reaction to a failed check, not tenter's wording, so a neutral error covers them without imitating tenter; the operator bars pre-recorded behaviour that mimics a real tool, which rules out option (b).
- 12-19 14:43 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 14:07 settle by ly:RELAY: relayed the answerer's answer to question #10048 to ly:tent-policy-agent-cache:plan, because the answerer answered within the run's records
- 12-19 14:07 settle by ly:RELAY: recorded the answerer's decision "The plan bumps to tenter v0.16.0 and copies its lym-agent fixture whole, session_bytes included" on question #10048 from ly:tent-policy-agent-cache:plan, because the run's records settle the call, so lym recorded it and the orch reads it in the batched report; it rests on: Board entry, "Added by the orch (2026-12-19)": "The release to take is tenter v0.16.0, tag on c256f7e: it carries D1 and D11 fixture changes and session_bytes 1048576 in the lym-agent fixture."; Same section: "Copy that fixture whole, budget included; this replaces D9's budgets unchanged for session_bytes."; Decision record, D1: "This design's change bumps lym's `go.mod` to that release and takes the fixture into lym's copy in the same change."
- 12-19 14:07 board-write by operator: changed T6 tent-policy-agent-cache: record_body_sha256; replaced the decision record of T6 tent-policy-agent-cache
- 12-19 14:05 settle by ly:RELAY: started an answerer for question #10048 from ly:tent-policy-agent-cache:plan, because an answerer reads the run's records before its question reaches the orch
- 12-19 13:43 run-start by ly:DOBBY: started the run's first pass
- 12-19 11:23 board-write by ly:orch: changed T6 tent-policy-agent-cache: depends_on, because Gate speed first: it shares internal/gatecli and docs with the gate-speed chain, so it now runs after that chain ends.
- 12-19 11:13 board-write by ly:orch: changed T6 tent-policy-agent-cache: body, because tent-session-bytes-overrun found tenter v0.16.0 carries this task fixture changes and the raised budget, so the budget lands with this task fixture copy.

## U2 step-cold-restore-sent-32a623a0

- 12-19 16:23 board-write by ly:triage: changed U2 step-cold-restore-sent-32a623a0: triage_skip, because note step-cold-restore-sent-32a623a0 is of type user, which lym board entry-types makes never a task, and it needs the operator

## finalize-read-sharing

- 12-19 15:50 landing by ly:DOBBY: finalize-read-sharing: landed as fbe14723c31b
- 12-19 15:42 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 15:42 settle by ly:orch: resume
- 12-19 15:42 settle by ly:orch: circling accept: Code-Bouncer round 1
- 12-19 15:42 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 15:42 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 15:42 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 15:20 settle by ly:RELAY: relayed the answerer's answer to question #10098 to ly:finalize-read-sharing:darn, because the answerer answered within the run's records
- 12-19 15:19 settle by ly:RELAY: batched the held-turn notice #10099 of ly:finalize-read-sharing:darn, because an answerer works on its question #10098
- 12-19 15:19 settle by ly:RELAY: started an answerer for question #10098 from ly:finalize-read-sharing:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 15:08 run-start by ly:DOBBY: started the run's first pass
- 12-19 14:05 board-write by ly:orch: changed T2 finalize-read-sharing: released, status draft → none, because Production git cost found by loomcli-pair-beam-git-cut; gate speed first.
- 12-19 14:05 board-write by ly:orch: changed T2 finalize-read-sharing: depends_on
- 12-19 14:05 board-write by ly:orch: created T2 finalize-read-sharing (task)

## test-growth-guard

- 12-19 15:41 landing by ly:DOBBY: test-growth-guard: landed as ee8554667274
- 12-19 15:32 settle by ly:orch: resume
- 12-19 15:32 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 15:32 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 15:32 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 15:32 settle by arbiter: driver spawn at blocked of Code-Burler-Fix: arbiter spawned, to attempt-2
- 12-19 15:31 settle by tackler: driver spawn at blocked of Code-Burler-Fix: tackler spawned, to attempt-1
- 12-19 15:21 settle by ly:RELAY: dropped the run-watch item of test-growth-guard, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-19 15:21 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 15:21 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 15:21 settle by arbiter: circling continue: Code-Bouncer round 1, because Arbiter ruling F5: option (a). The board entry names one way out, lym gate baseline raise <package> --reason <why>, the same verb as the cost rise and with no extra flag, so the coupling the change description states is kept as the narrower reading; option (b), a separate count-only raise kind, is not taken. The fixer states in the test count section of pattern/PATTERN-test-speed.md that the rise also drops the package's cost baselines until the landing sets them again; the raise Long help already says so. Round 1's re-review of the F1-F3 fixes also needs the round.
- 12-19 14:40 run-start by ly:DOBBY: started the run's first pass
- 12-19 14:35 board-write by ly:orch: changed T20 test-growth-guard: released
- 12-19 14:25 board-write by ly:orch: changed T20 test-growth-guard: released, status draft → none, because Operator chose option 1, 2026-12-19.
- 12-19 14:25 board-write by ly:orch: changed T20 test-growth-guard: depends_on
- 12-19 14:25 board-write by ly:orch: created T20 test-growth-guard (task)

## peer-slots-verb

- 12-19 15:26 landing by ly:DOBBY: peer-slots-verb: landed as ce9b313ff86f
- 12-19 14:45 run-start by ly:DOBBY: started the run's first pass
- 12-19 14:45 board-write by ly:orch: changed T7 peer-slots-verb: released, status draft → none
- 12-19 14:44 board-write by ly:orch: changed T7 peer-slots-verb: touches
- 12-19 14:44 board-write by ly:orch: created T7 peer-slots-verb (task)

## T22 git-reads-in-pro-followup-da5076

- 12-19 15:14 board-write by ly:orch: removed T22 git-reads-in-pro-followup-da5076
- 12-19 15:03 board-write by ly:triage: changed T22 git-reads-in-pro-followup-da5076: body, handle E4 → T22, kind note → task, labels, profile none → solid, recipe none → darn, status none → draft, touches, because triage of note git-reads-in-pro-followup-da5076: a lone enhancement note makes a darn task (board entry-types), profile solid as a wide change to the test rig
- 12-19 15:02 board-write by operator: created E4 git-reads-in-pro-followup-da5076 (note)

## git-reads-in-process

- 12-19 15:11 landing by ly:DOBBY: git-reads-in-process: landed as 01ccb3803fec
- 12-19 15:02 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 15:02 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-2
- 12-19 15:02 settle by arbiter: circling accept: Code-Bouncer round 2, because Arbiter ruling F1: accept 5,404 tier1 git calls for internal/fabricengine as the outcome, per the parent's recorded ruling parent-4c461b; no fixer work, follow-up note for the test-rig git. Round 2 is at the hard cap with no BLOCKING finding and no red gate.
- 12-19 14:48 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 14:48 settle by ly:orch: resume
- 12-19 14:48 settle by ly:orch: circling continue: Code-Bouncer round 1
- 12-19 14:48 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 14:48 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 14:48 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 14:48 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 14:48 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 13:48 settle by ly:RELAY: relayed the answerer's answer to question #10026 to ly:git-reads-in-process:darn, because the answerer answered within the run's records
- 12-19 13:47 settle by ly:RELAY: started an answerer for question #10026 from ly:git-reads-in-process:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 13:45 run-start by ly:DOBBY: started the run's first pass
- 12-19 13:45 board-write by ly:orch: changed T3 git-reads-in-process: released, status draft → none, because Gate speed first; operator wants the most done today.
- 12-19 13:45 board-write by ly:orch: created T3 git-reads-in-process (task)

## P1 peer-machines

- 12-19 14:47 board-write by ly:orch: changed P1 peer-machines: status done → none
- 12-19 14:46 board-write by ly:orch: changed P1 peer-machines: status none → done

## T5 dobby-pass-wave-followup-a0c69b

- 12-19 14:46 board-write by ly:orch: changed T5 dobby-pass-wave-followup-a0c69b: project gate-speed → unattended-nights
- 12-19 14:22 board-write by ly:orch: changed T5 dobby-pass-wave-followup-a0c69b: depends_on
- 12-19 13:13 board-write by ly:orch: changed T5 dobby-pass-wave-followup-a0c69b: released, status draft → none, because Full auto draft offer; chained after the overlapping tasks.
- 12-19 13:13 board-write by ly:orch: changed T5 dobby-pass-wave-followup-a0c69b: depends_on
- 12-19 13:01 board-write by ly:triage: changed T5 dobby-pass-wave-followup-a0c69b: handle E4 → T5, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because Triage of note E4 alone (dobby-pass-wave-followup-a0c69b): an enhancement note becomes a darn task, profile solid because it spans several packages and a session hook.
- 12-19 13:01 board-write by operator: created E4 dobby-pass-wave-followup-a0c69b (note)

## baseline-stale-branch

- 12-19 14:35 landing by ly:DOBBY: baseline-stale-branch: landed as ffbdc9460d93
- 12-19 14:26 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 14:26 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 14:26 settle by arbiter: circling accept: Code-Bouncer round 1, because Arbiter ruling on F2: the hand-back form, in which the gate fails the package, names the lacked landing in its line and names the merge of the parent branch as the way forward that the sent-back run performs, builds the Change's merge-and-re-run branch. This is the narrower reading the entry admits; a gate that merges into the tree it tests would change the tree under test. The rulings leave no fixer work; F1, the one BLOCKING finding, is closed by the verifier, and the round's live gate is not red.
- 12-19 13:54 run-start by ly:DOBBY: started the run's first pass
- 12-19 13:54 board-write by ly:orch: changed T7 baseline-stale-branch: released, status draft → none, because Halted two runs today; full auto, gate speed first.
- 12-19 13:54 board-write by ly:orch: created T7 baseline-stale-branch (task)

## loomcli-pair-beam-git-cut

- 12-19 14:31 landing by ly:DOBBY: loomcli-pair-beam-git-cut: landed as 1775c4d8e040
- 12-19 14:23 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 14:23 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 14:23 settle by arbiter: circling accept: Code-Bouncer round 1, because Arbiter ruling F3: the per-package git listing was the measurement step that chose the cuts, done through the census calls the record's first added entry allowed and acted on in its second added entry and the change description's caller breakdown; not a separate deliverable, so no fixer work. F1 and F2 are closed by the verifier, no BLOCKING finding is open and the live gate is not red.
- 12-19 14:05 settle by ly:RELAY: relayed ly:orch's answer to question #10039 to ly:loomcli-pair-beam-git-cut:darn, because the orch answered the forward of the question
- 12-19 14:04 settle by ly:orch: decision add: Land the in-scope cuts; production git goes to separate tasks, because The rest of the git cost lives in landingshed, hubforge and fabricengine, outside this run's touches and partly under git-reads-in-process; a separate task per area keeps runs from colliding.
- 12-19 14:04 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 14:04 settle by ly:RELAY: handed question #10039 on to ly:orch, because the answerer escalated: The records do not answer this, and two of the hand-on cases hold. Option (b) widens the run's scope. It adds read sharing in landingshed's Finalize and/or a cheaper hubforge/fabricengine pair add, outside the entry's touches (internal/loomcli, internal/pairteardown, internal/beamcli). It also adds census calls beyond the record's "The six census calls are allowed as asked, one package each at tier1, before on the base and after on the final commit". Option (a) ends the run below the entry's "Done when": "Each package's tier1 git calls fall by at least a third, with no rule left untested." The asker reports -28% pairteardown, -29% beamcli and -7% loomcli. Neither the entry nor the record says the run may end short of that bar. Accepting the shortfall is a choice the record leaves open. The record's scope ruling (callers and fixtures in the three packages, no internal/gitrepo edit, a board note for a read only gitrepo can serve) does not settle what happens when the bar is missed for reasons outside those packages. For the orch's decision: the asker says pairteardown's true "after" figure is unmeasured, because its census run had a failing subtest and the fix in 578ad1e5b also drops one more pair. The record allows the "after" call "on the final commit". The asker asks for leave for one more census call per package under (b), and says pairteardown needs a re-run in any case. These figures are the asker's and were not re-measured here.
- 12-19 14:04 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 14:04 settle by ly:RELAY: started an answerer for question #10039 from ly:loomcli-pair-beam-git-cut:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 13:48 settle by ly:RELAY: relayed ly:orch's answer to question #10025 to ly:loomcli-pair-beam-git-cut:darn, because the orch answered the forward of the question
- 12-19 13:48 settle by ly:orch: decision add: Measure with the git census; leave internal/gitrepo to git-reads-in-process, because git-reads-in-process owns internal/gitrepo; two runs editing the same methods would conflict at landing.
- 12-19 13:48 settle by ly:RELAY: handed question #10025 on to ly:orch, because the answerer escalated: The question's second point needs a view across runs: it proposes how to split the edits of internal/gitrepo between this run and the sibling run git-reads-in-process (T3), and asks for a different split if one is wanted. The record states no split: its Scope and Decisions sections are empty. The entry's Change section says only "Move reads onto the in-process go-git reader in `internal/gitrepo` where the caller goes through it", and its touches list names internal/loomcli, internal/pairteardown and internal/beamcli. The first point, leave for the six measurement calls, is covered by the records and can be allowed as asked. It rests on the Change line "Per package, list the git processes a tier1 run starts, grouped by subcommand and by caller" and on the Done when line "Each package's tier1 git calls fall by at least a third". The command matches the Method section of docs/research/git-call-census.md, `--host local` included, and compares git counts, not times. That section also reports that the census flags left three subtests of internal/loomcli failing, so their git was missing from that census. The asker also asks for the answer to be recorded as a decision.
- 12-19 13:48 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 13:47 settle by ly:RELAY: started an answerer for question #10025 from ly:loomcli-pair-beam-git-cut:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 13:45 run-start by ly:DOBBY: started the run's first pass
- 12-19 13:45 board-write by ly:orch: changed T4 loomcli-pair-beam-git-cut: released, status draft → none, because Gate speed first; operator wants the most done today.
- 12-19 13:45 board-write by ly:orch: created T4 loomcli-pair-beam-git-cut (task)

## answerer-verdict-seq-field

- 12-19 14:07 landing by ly:DOBBY: answerer-verdict-seq-field: landed as 215fa5d7bb3c
- 12-19 14:07 board-write by operator: removed T1 answerer-verdict-seq-field
- 12-19 13:47 run-start by ly:DOBBY: started the run's first pass
- 12-19 13:47 board-write by ly:orch: changed T1 answerer-verdict-seq-field: depends_on
- 12-19 13:17 board-write by ly:triage: changed T1 answerer-verdict-seq-field: released, status draft → none, because triage agent releases the darn task made from note answerer-verdict-seq-field, its waits set
- 12-19 13:17 board-write by ly:triage: changed T1 answerer-verdict-seq-field: depends_on, because the waits the triage line names for answerer-verdict-seq-field
- 12-19 13:17 board-write by ly:triage: changed T1 answerer-verdict-seq-field: handle B1 → T1, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because B1 answerer-verdict-seq-field: lone bug note, a darn task of profile light by lym board entry-types
- 12-19 13:17 board-write by ly:orch: created B1 answerer-verdict-seq-field (note)

## dobby-pass-gate-remaining-calls

- 12-19 14:02 landing by ly:DOBBY: dobby-pass-gate-remaining-calls: landed as 0640d281d74f
- 12-19 13:54 settle by ly:orch: resume
- 12-19 13:53 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 13:53 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 13:53 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 13:53 settle by arbiter: driver spawn at blocked of Code-Burler-Fix: arbiter spawned, to attempt-2
- 12-19 13:50 settle by tackler: driver spawn at blocked of Code-Burler-Fix: tackler spawned, to attempt-1
- 12-19 13:43 settle by ly:RELAY: dropped the run-watch item of dobby-pass-gate-remaining-calls, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-19 13:43 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 13:43 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 13:42 settle by arbiter: circling continue: Code-Bouncer round 1, because Arbiter ruling on F3: the board entry asks for the earlier gate only for an in-process pass, so take the narrower reading (b): call gateNetworkCalls early in armAt only when c.inProcess != nil, and restore the call at the top of wire for a pass in a process of its own; the next round's fixer makes that change.
- 12-19 13:05 run-start by ly:DOBBY: started the run's first pass
- 12-19 09:40 board-write by ly:triage: changed T2 dobby-pass-gate-remaining-calls: released, status draft → none, because triage release of the bug task made from note dobby-pass-gate-remaining-calls, waits set
- 12-19 09:39 board-write by ly:triage: changed T2 dobby-pass-gate-remaining-calls: depends_on, because triage of dobby-pass-gate-remaining-calls: chains after dobby-pass-wave-followup-0ae4d0, which shares internal/battencli, as the board notice asks
- 12-19 09:39 board-write by ly:triage: changed T2 dobby-pass-gate-remaining-calls: depends_on, because triage of dobby-pass-gate-remaining-calls: keeps the note wait on the pause gate and chains after panic containment, which shares internal/battencli, as the board notice asks
- 12-19 09:39 board-write by ly:triage: changed T2 dobby-pass-gate-remaining-calls: handle B1 → T2, kind note → task, labels, profile none → solid, recipe none → darn, status none → draft, touches, because triage of note dobby-pass-gate-remaining-calls: a bug note becomes a darn task, solid for a change across several packages (entry-types)

## farmlive-release-only

- 12-19 13:56 landing by ly:DOBBY: farmlive-release-only: landed as 100899c56edb
- 12-19 13:54 settle by ly:RELAY: mailed ly:orch the chase item with its orch instruction, because the orch verdict of the item's kind
- 12-19 13:44 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 13:44 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 13:36 settle by ly:RELAY: relayed ly:orch's answer to question #10016 to ly:farmlive-release-only:describe, because the orch answered the forward of the question
- 12-19 13:36 settle by ly:RELAY: handed question #10016 on to ly:orch, because the answerer escalated: The records do not say whether the describe agent may read a source outside its list, so this is a case of doubt and of granting what the record does not state. Its prompt says "Read only these sources" and the archived summary is not one of them. decision-record.md line 31 names the three changes (tiers.tier5 with its watch_paths; gates.release with tiers [5] and scope all; tier 5 added to gates.batch, webster-fix, darn-write, code-burler-fix and harden-burler-fix), but not the tier5 entry's fields or the watch_paths patterns, and it says the hub orch applies them after landing. Those values are in the run's own worktree, at _lym/landing/summary-20261219T133441Z.md lines 38-41. Suggested ruling, for the orch to weigh: allow the read for those lines only, with the values checked against the current diff before they are carried, since the earlier description may predate later fixes. The orch is the one who applies the config and needs the values.
- 12-19 13:36 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 13:35 settle by ly:RELAY: started an answerer for question #10016 from ly:farmlive-release-only:describe, because an answerer reads the run's records before its question reaches the orch
- 12-19 13:25 settle by ly:RELAY: dropped the run-watch item of farmlive-release-only, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-19 13:25 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 13:25 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 13:24 settle by arbiter: circling continue: Code-Bouncer round 1, because Arbiter ruling F1: option (a). Keep the crash-report .NET test in tier5 with no upkeep marker, since the board entry asks that a diff touching internal/farmlive runs its tests in that run's gate, and a marker naming release refuses every gate until gates.release is declared. The fixer rewords pattern/PATTERN-test-speed.md's upkeep carve-out to say plainly that this tier5 .NET test runs at a task key whose change touches a gate.tiers.tier5.watch_paths path and why that is accepted, and replaces the false reason in _lym/landing/summary.md (tier5 already keeps the test out of every task gate) with that account.
- 12-19 13:06 settle by ly:RELAY: relayed ly:orch's answer to question #9998 to ly:farmlive-release-only:darn, because the orch answered the forward of the question
- 12-19 13:06 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 13:06 settle by ly:orch: decision add: The hub orch applies the tier5 gate config after landing, because gate.yaml is hub-wide and a run may not write it; the installed lym may not accept watch_paths or a release gate key until the landing's build is installed, so the config follows the landing.
- 12-19 13:06 settle by ly:RELAY: handed question #9998 on to ly:orch, because the answerer escalated: The records do not settle this, so the orch decides it. Two of the hand-on cases hold. It needs a view across runs: the change is to the hub-wide gate.yaml, which every run of the hub reads. It adds tier5 to gates.batch, gates.webster-fix, gates.darn-write, gates.code-burler-fix and gates.harden-burler-fix, and declares gates.release. Someone outside this run has to apply it. It is not a decision the answerer may settle. The entry's Change section asks for a tier that the deploy runs before a release, and that a diff touching farmlive or the farm, release and peer code still runs in that run's gate. The entry does not name the tier's definition, its watch_paths or which gates list it, and it does not say who applies hub config. The decision record holds only the entry's Goal, with its other sections empty and no "Added after Discussion" entry, and the run has no plan. The request resolves no contradiction and is not a "No test seam" record. For the orch to weigh: - The asker states that, until the config is applied, no gate runs farmlive and the deploy refuses to sign a release. - The entry's Limits ask for gate tier times before and after from `lym gate report`. The asker states the after figures cannot be measured until the change lands and the config is in. Its before figures are finalize tier2 median 168 s wall and 788 CPU s, with farmlive's share about 87 CPU s at tier1 and 98.5 CPU s at tier2 on neve. - The asker says the installed lym runs the old gate code. The answerer did not check whether that lym accepts `watch_paths` or a `release` gate key, so check this before applying the config. - The full commands are in the asker's question (from ly:farmlive-release-only:darn; code committed in 5c3de5816 and ee115404a). The answerer did not verify them against the diff.
- 12-19 13:06 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 13:06 settle by ly:RELAY: started an answerer for question #9998 from ly:farmlive-release-only:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 12:55 run-start by ly:DOBBY: started the run's first pass
- 12-19 11:23 board-write by ly:orch: changed T10 farmlive-release-only: depends_on, because Gate speed first: chain on internal/gatecli through gatecli-test-cost-cut, not on tent-policy-agent-cache.
- 12-19 09:52 board-write by ly:orch: changed T10 farmlive-release-only: released, status draft → none, because Full auto, on the operator's word that farmlive needs testing seldom.
- 12-19 09:52 board-write by ly:orch: created T10 farmlive-release-only (task), because The operator: farmlive is absurdly slow and needs testing seldom; it is the costliest package in tier 1 and runs in nearly every gate because its tests build lym.

## boardengine-git-calls-rest

- 12-19 13:35 landing by ly:DOBBY: boardengine-git-calls-rest: landed as 7e73f8e3d13c
- 12-19 13:35 board-write by operator: removed T3 boardengine-git-calls-rest
- 12-19 13:27 settle by ly:RELAY: dropped the run-watch item of boardengine-git-calls-rest, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-19 13:27 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 13:27 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 13:27 settle by arbiter: circling continue: Code-Bouncer round 1, because budget cause: open BLOCKING gc-off-pairs-repeated-literal-in-initquietbare (F5) is not deferred and the continue is open, so one more round; the fixer's commit 82bc47326 already makes initQuietBare range over autoGCOffSettings, for round 2 to confirm
- 12-19 12:55 run-start by ly:DOBBY: started the run's first pass
- 12-19 12:48 board-write by ly:orch: changed T3 boardengine-git-calls-rest: body, because Two pattern findings of boardengine-broad-flow-tests accepted at its hard cap; this task rewrites the same fixtures next.
- 12-19 12:47 board-write by ly:orch: changed T3 boardengine-git-calls-rest: depends_on, because Shares internal/boardengine with boardengine-broad-flow-tests; battencli-broad-flow-tests has landed.
- 12-19 12:47 board-write by ly:orch: changed T3 boardengine-git-calls-rest: released, status draft → none, because Full auto, gate speed first: the production-side git cut the four broad-flow rewrites pointed to.
- 12-19 12:47 board-write by ly:orch: changed T3 boardengine-git-calls-rest: body, touches, because Release prep: the note names the landing code and shared hub builder too; the operator asked that wide rewrites go to subagents.
- 12-19 12:38 board-write by ly:orch: changed T3 boardengine-git-calls-rest: body, because battencli-broad-flow-tests ruled at code round 2: its rest is per-flow pair builds, item 1 of this note.
- 12-19 12:34 board-write by ly:orch: changed T3 boardengine-git-calls-rest: body, title, because loomcli-broad-flow-tests ruled at code round 1: its rest is the landing code own git, the same production-side cut as boardengine.
- 12-19 12:32 board-write by ly:triage: changed T3 boardengine-git-calls-rest: handle E4 → T3, kind note → task, labels, profile none → solid, recipe none → darn, status none → draft, touches, because Lone enhancement note boardengine-git-calls-rest becomes a darn task, profile solid since the shared hub builder is used across test packages (entry-types: wide change).
- 12-19 12:32 board-write by ly:orch: created E4 boardengine-git-calls-rest (note), because Rest of the cut boardengine-broad-flow-tests could not reach by rewriting tests (ruled at code round 2).

## reedcli-ctrlc-smoke-flaky

- 12-19 13:30 landing by ly:DOBBY: reedcli-ctrlc-smoke-flaky: landed as 14742590d0dc
- 12-19 13:30 board-write by operator: removed T4 reedcli-ctrlc-smoke-flaky
- 12-19 13:17 settle by ly:RELAY: relayed ly:orch's answer to question #9996 to ly:reedcli-ctrlc-smoke-flaky:darn, because the orch answered the forward of the question
- 12-19 13:17 settle by ly:orch: decision add: No test seam: the Ctrl-C smoke flake is a scheduling race, because The failure depends on scheduling under load on Septim, so no test fails on the merge base every time.
- 12-19 13:17 settle by ly:RELAY: handed question #9996 on to ly:orch, because the answerer's verdict does not read: yaml: unmarshal errors: line 16: cannot unmarshal !!seq into string
- 12-19 13:17 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 13:17 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 13:02 settle by ly:RELAY: batched the held-turn notice #9997 of ly:reedcli-ctrlc-smoke-flaky:darn, because an answerer works on its question #9996
- 12-19 13:01 settle by ly:RELAY: started an answerer for question #9996 from ly:reedcli-ctrlc-smoke-flaky:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 12:56 board-write by ly:orch: changed T4 reedcli-ctrlc-smoke-flaky: released, status draft → none, because Full auto: the gate-speed queue is empty and this flake fails landings.
- 12-19 12:46 board-write by ly:triage: changed T4 reedcli-ctrlc-smoke-flaky: body, handle B1 → T4, kind note → task, labels, profile none → light, recipe none → darn, status none → draft, touches, because Note reedcli-ctrlc-smoke-flaky alone: a bug note becomes a darn task of profile light (board entry-types).
- 12-19 12:46 board-write by ly:orch: created B1 reedcli-ctrlc-smoke-flaky (note), because Board tidy 20261219T124349Z: the same subtest flaked in two landings today; a flake costs every landing a rerun.

## dobby-pass-wave-followup-0ae4d0

- 12-19 13:06 landing by ly:DOBBY: dobby-pass-wave-followup-0ae4d0: landed as 88e7148e827d
- 12-19 13:01 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 13:01 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-2
- 12-19 13:00 settle by arbiter: circling accept: Code-Bouncer round 1, because Arbiter ruling F1: the waiter-written driver beat stands as the board entry's live-or-dead record (the entry's 'such as a heartbeat the driver writes'). childDriving only skips passes for a child whose shed state is running, and every halting stop leaves that state, so the beat's stale window matters only while a driver handles a yield or an error stop, and in the halt only for a strand that dies before its first waiter; that gap is accepted and filed as a follow-up note. F2 and F3 were fixed in round 1 (d739d90f8, 0da6a7b2a); no fixer work is left and the live gate is not red.
- 12-19 12:58 settle by arbiter: driver restep at blocked of Code-Burler-Fix: arbiter resume of the tackler's hand-back, to Code-Burler-Fix
- 12-19 12:58 settle by arbiter: driver spawn at blocked of Code-Burler-Fix: arbiter spawned, to attempt-1
- 12-19 12:56 settle by tackler: driver spawn at blocked of Code-Burler-Fix: tackler spawned, to attempt-1
- 12-19 12:29 run-start by ly:DOBBY: started the run's first pass

## gatecli-test-cost-cut

- 12-19 12:56 landing by ly:DOBBY: gatecli-test-cost-cut: landed as 677a579601ab
- 12-19 12:25 settle by ly:RELAY: relayed the answerer's answer to question #9953 to ly:gatecli-test-cost-cut:darn, because the answerer answered within the run's records
- 12-19 12:25 settle by ly:RELAY: batched the held-turn notice #9954 of ly:gatecli-test-cost-cut:darn, because an answerer works on its question #9953
- 12-19 12:25 settle by ly:RELAY: started an answerer for question #9953 from ly:gatecli-test-cost-cut:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 12:22 run-start by ly:DOBBY: started the run's first pass
- 12-19 11:23 board-write by ly:orch: changed T9 gatecli-test-cost-cut: depends_on, because Gate speed first: drop the wait on tent-policy-agent-cache; it shares internal/gatecli with gate-report-slowest-tests.
- 12-19 09:47 board-write by ly:orch: changed T9 gatecli-test-cost-cut: released, status draft → none, because Full auto: a P2 test cut the operator asked for.
- 12-19 09:47 board-write by ly:orch: created T9 gatecli-test-cost-cut (task), because gatecli is the costliest package in tier 2 (107 s CPU) and over its 60 s budget, so it sets the tier's wall time.

## boardengine-broad-flow-tests

- 12-19 12:56 landing by ly:DOBBY: boardengine-broad-flow-tests: landed as e44be096bd77
- 12-19 12:49 settle by ly:orch: resume
- 12-19 12:49 settle by ly:orch: hold lift, because Full auto on the operator's word: the open BLOCKING findings are two test-pattern fixes carried into boardengine-git-calls-rest, accepted at the hard cap.
- 12-19 12:49 settle by ly:RELAY: dropped the run-watch item of boardengine-broad-flow-tests, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-19 12:49 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 12:49 settle by ly:orch: circling accept: Code-Bouncer round 3
- 12-19 12:49 knock-off by ly:DOBBY: knock-off boardengine-broad-flow-tests Code-Bouncer/20261219T124853.134680388Z-5: awaiting at Code-Bouncer, class budget-escalation, halt 3 at this row; lym settled what its bounds allow and handed the halt back; waiting: bouncer Code-Bouncer: round 3 escalated to the parent (cause: budget); brief at _lym/reviews/code/round-3-escalation.md; the round is at or past the perch's hard cap, so it can only be accepted: decid; way forward: reply here with how to settle it
- 12-19 12:49 settle by ly:RELAY: mailed ly:orch the run-post item with its info instruction, because the info verdict of the item's kind
- 12-19 12:49 settle by ly:RELAY: mailed ly:orch the run-post item with its info instruction, because the info verdict of the item's kind
- 12-19 12:49 settle by ly:RELAY: held boardengine-broad-flow-tests: the halt Code-Bouncer/20261219T124853.134680388Z-5 waits for the operator (settle: operator); way forward: the operator settles the halt, then lifts the hold with `lym tender resume boardengine-broad-flow-tests`, because the halt is stamped settle: operator, so the run waits for the operator
- 12-19 12:48 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 12:48 settle by ly:orch: resume
- 12-19 12:48 settle by ly:orch: circling accept: Code-Bouncer round 3
- 12-19 12:48 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 12:48 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 12:48 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 12:48 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 12:33 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 12:33 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-3
- 12-19 12:33 settle by arbiter: circling continue: Code-Bouncer round 2, its segment's extra round past the hard cap granted, because Budget escalation at round 2 (hard cap) with F1 (git-calls-halving-bar-not-met) open and not deferred; the continue is open and the accept closed, so the budget rule continues. Extra round granted: the parent's ruling parent-1224e1 in the decision record's Rulings accepts 4,090 tier1 git calls in place of the halving, which answers F1 with no fixer work left, and the round-2 fixer's commits e1f4d9cc1 (gitkit.CommitOnBare via one git fast-import, shared by other packages) and 2346c0cec are not yet reviewed, since round 2 reviewed d8202fee2. Round 3 re-reviews HEAD against that ruling. No finding ruled in scope.
- 12-19 12:32 settle by ly:orch: resume
- 12-19 12:32 settle by ly:orch: circling accept: Code-Bouncer round 2
- 12-19 12:32 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 12:32 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 12:32 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 12:32 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-2
- 12-19 12:17 settle by ly:RELAY: dropped the run-watch item of boardengine-broad-flow-tests, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-19 12:17 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 12:17 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 12:17 settle by arbiter: circling continue: Code-Bouncer round 1, because F1 ruled in scope: the board entry's second Done-when item, carried verbatim in the decision record's Goal, requires internal/boardengine's tier1 git calls per lym gate report to fall by at least half (5,382 to 2,691 or fewer); option (a) would drop a Done-when item, which only the operator may do. The next round's fixer rewrites the remaining git-running tests as broad flows over shared or registered hubs and re-measures. F2 is resolved; F3-F5 were fixed in round 1.
- 12-19 11:25 board-write by ly:orch: changed T16 boardengine-broad-flow-tests: released, status draft → none, because Operator 2026-12-19: gate speed by whole-package test restructures; full auto release.
- 12-19 11:24 board-write by ly:orch: created T16 boardengine-broad-flow-tests (task), because Operator 2026-12-19: gate speed needs whole-package restructures like fabricengine's; this package ranks high on git calls in lym gate report.

## battencli-broad-flow-tests

- 12-19 12:47 landing by ly:DOBBY: battencli-broad-flow-tests: landed as c1deec93ec2f
- 12-19 12:46 board-write by operator: removed T11 battencli-broad-flow-tests
- 12-19 12:38 settle by ly:orch: resume
- 12-19 12:38 settle by ly:orch: circling accept: Code-Bouncer round 2
- 12-19 12:38 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 12:38 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 12:38 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 12:38 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-2
- 12-19 12:32 settle by ly:RELAY: dropped the run-watch item of battencli-broad-flow-tests, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-19 12:32 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 12:32 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 12:31 settle by arbiter: circling continue: Code-Bouncer round 1, because F1 is settled by the board entry: its Done when asks the package's tier1 git calls to fall by at least half (at or below 4238 against the 8476 baseline), and the decision record drops no part of that bar. 5464 does not meet it, so the next round's fixer folds further per-test fixtures (landpull's remaining copies, the four teardownflow tests, pairflow/runshedflow/readoptflow taskHub copies first) and takes the after figure from the verify gate's record. F2 is closed by f5bde201f.
- 12-19 11:29 settle by ly:RELAY: relayed ly:orch's answer to question #9919 to ly:battencli-broad-flow-tests:darn, because the orch answered the forward of the question
- 12-19 11:29 settle by ly:orch: decision add: No per-group measurement calls; tier1 only, because Eight base-tree gate calls cost more gate time than the ranking gains, and the fixture sites are readable in the code; the git cost is in tier1 alone.
- 12-19 11:29 settle by ly:RELAY: handed question #9919 on to ly:orch, because the answerer escalated: The records do not state this leave, so case "you are in doubt" holds, and granting it would give what neither record grants. The board entry sets the target ("The package's git calls per tier run, as `lym gate report` gives them, fall by at least half.") but names no measurement or filtered gate calls. The decision record was written from the entry with no interview, and its Decisions, Constraints and Auto-mode assumptions are empty. The run has no plan. The asker wants up to nine tier1 gate calls on ./internal/battencli: eight filtered by -run on the unchanged base, to read per-group git counts, and one whole-package call after the rewrite. It says it can restructure without them and leave the after figure to the verify gate's record. Its scope note (rewrite tier1 tests only, tier0 tests stay) is an own call the entry does not state either: the Aim says to rewrite the tests of internal/battencli without naming a tier.
- 12-19 11:29 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 11:29 settle by ly:RELAY: started an answerer for question #9919 from ly:battencli-broad-flow-tests:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 11:25 run-start by ly:DOBBY: started the run's first pass
- 12-19 11:25 board-write by ly:orch: changed T11 battencli-broad-flow-tests: released, status draft → none, because Operator 2026-12-19: gate speed by whole-package test restructures; full auto release.
- 12-19 11:24 board-write by ly:orch: created T11 battencli-broad-flow-tests (task), because Operator 2026-12-19: gate speed needs whole-package restructures like fabricengine's; this package ranks high on git calls in lym gate report.

## fabriccli-broad-flow-tests

- 12-19 12:43 landing by ly:DOBBY: fabriccli-broad-flow-tests: landed as a7439bf97a70
- 12-19 11:47 settle by ly:RELAY: relayed ly:orch's answer to question #9943 to ly:fabriccli-broad-flow-tests:darn, because the orch answered the forward of the question
- 12-19 11:47 settle by ly:orch: decision add: Option 1: broad flows, drop CLI re-tests of rules held lower down, because Duplicate coverage of rules owned by lower layers is the narrow-test pile the operator rejects, and the cost is the verb runs, not the fixtures; the bar was an estimate set before the package was measured. df347ad19 already moved repository config and remote URL reads in process, so option 3's premise needs checking first.
- 12-19 11:46 settle by ly:RELAY: handed question #9943 on to ly:orch, because the answerer escalated: The records do not settle the scope call: it is a design choice they leave open, and option 1 may miss a stated bar. "Done when" in the board entry, repeated under Goal in the decision record, asks two things: "Every behaviour the old tests asserted is asserted by a flow test, or the change description names why it is dropped" and "The package's git calls per tier run, as `lym gate report` gives them, fall by at least half." The first line allows a drop that the change description explains. Neither line says which drops are acceptable, or that a fall under half passes. The asker estimates 35-50% for option 1 (recommended) and 10-20% for option 2, so choosing means deciding how much coverage to trade for the bar, or relaxing the bar. The record's Scope, Decisions, Constraints and Acceptance criteria sections are empty, and no plan exists. Option 3 changes production git calls, outside the entry's Aim ("Rewrite the tests of `internal/fabriccli`") and its `touches: internal/fabriccli`. Lines 9-10 of docs/research/test-git-call-sources.md say `git-lookups-in-process` already acted on the lookup cut, so the orch may want to check that option's premise (the 20% remote get-url and config --list share) before filing a task. The per-test call figures are the asker's own measurements, which I did not verify.
- 12-19 11:46 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 11:46 settle by ly:RELAY: started an answerer for question #9943 from ly:fabriccli-broad-flow-tests:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 11:25 board-write by ly:orch: changed T17 fabriccli-broad-flow-tests: released, status draft → none, because Operator 2026-12-19: gate speed by whole-package test restructures; full auto release.
- 12-19 11:24 board-write by ly:orch: created T17 fabriccli-broad-flow-tests (task), because Operator 2026-12-19: gate speed needs whole-package restructures like fabricengine's; this package ranks high on git calls in lym gate report.

## loomcli-broad-flow-tests

- 12-19 12:41 landing by ly:DOBBY: loomcli-broad-flow-tests: landed as d564a52cbc8a
- 12-19 12:34 settle by ly:orch: circling accept: Code-Bouncer round 1
- 12-19 12:34 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 12:34 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 12:34 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 12:34 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 12:34 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 11:42 settle by ly:RELAY: relayed the answerer's answer to question #9940 to ly:loomcli-broad-flow-tests:darn, because the answerer answered within the run's records
- 12-19 11:41 settle by ly:RELAY: batched the held-turn notice #9941 of ly:loomcli-broad-flow-tests:darn, because an answerer works on its question #9940
- 12-19 11:41 settle by ly:RELAY: started an answerer for question #9940 from ly:loomcli-broad-flow-tests:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 11:25 board-write by ly:orch: changed T4 loomcli-broad-flow-tests: released, status draft → none, because Operator 2026-12-19: gate speed by whole-package test restructures; full auto release.
- 12-19 11:24 board-write by ly:orch: created T4 loomcli-broad-flow-tests (task), because Operator 2026-12-19: gate speed needs whole-package restructures like fabricengine's; this package ranks high on git calls in lym gate report.

## dobby-pass-panic-containment

- 12-19 12:30 landing by ly:DOBBY: dobby-pass-panic-containment: landed as d14247705a6a
- 12-19 11:33 settle by ly:RELAY: dropped the run-watch item of dobby-pass-panic-containment, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-19 11:33 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 11:33 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 11:32 settle by arbiter: circling continue: Code-Bouncer round 1, because F4 in scope as option (a): the board entry carries the bug label, whose rule asks a code fix for a test that reaches the bug, and a seam is one focused change (an unexported variant of RunPassInProcess taking the command builder, exported through export_test.go), so a No test seam entry would be false. Continue rather than accept: round 1 is below the hard cap, its judge verdict is CONTINUE over gating design findings F1 and F2, and the fixer's round-1 changes need a fresh review.
- 12-19 10:40 run-start by ly:DOBBY: started the run's first pass

## gate-report-slowest-tests

- 12-19 12:23 landing by ly:DOBBY: gate-report-slowest-tests: landed as c01609a3df63
- 12-19 11:23 run-start by ly:DOBBY: started the run's first pass
- 12-19 11:23 board-write by ly:orch: changed T3 gate-report-slowest-tests: depends_on, because Gate speed comes first (operator rule): the gate-speed chain runs before tent-policy-agent-cache, which now waits on it instead.
- 12-19 10:50 board-write by ly:orch: changed T3 gate-report-slowest-tests: body, because Folds F2 finding 1 into T3: same verb, same records, one task instead of two
- 12-19 09:47 board-write by ly:orch: changed T3 gate-report-slowest-tests: released, status draft → none, because Full auto: a P2 test cut the operator asked for.
- 12-19 09:47 board-write by ly:orch: created T3 gate-report-slowest-tests (task), because The fabricengine cut came from finding the few tests that repeat a seconds-long step; no verb names those tests today, so each cut starts with a hand search.

## dobby-reexec-hol-followup-ef7bb3

- 12-19 12:15 landing by ly:DOBBY: dobby-reexec-hol-followup-ef7bb3: landed as 8f4581ce0d7e
- 12-19 11:39 settle by ly:RELAY: relayed ly:orch's answer to question #9931 to ly:dobby-reexec-hol-followup-ef7bb3:darn, because the orch answered the forward of the question
- 12-19 11:39 settle by ly:orch: decision add: Measure from the dobby log as it stands, because The operator forbids parking or waiting for a time span, and the log already holds more than the one morning the bound rests on: the earlier days' re-exec lines bound each hold just as the new lines do.
- 12-19 11:38 settle by ly:RELAY: handed question #9931 on to ly:orch, because the answerer escalated: The records state the precondition but not what to do when it is unmet. The entry says "Once it has landed, measure the holds over a day of landings from those lines, and retune reexecHoldBound if the figures call for a different value", and the decision record repeats that in its Goal with empty Scope, Decisions and Acceptance criteria. The lines landed in 0809ebc34 at 12:21 on 2026-12-19 and the asker asked at about 12:37, so no day of landings can exist yet. Parking or requeueing the run touches the start queue, and dropping it or measuring a shorter span changes what the entry asks, so none of options (a), (b) or (c) follows from the records. Naming a dobby log the asker may read is not covered by the records either. The orch decides whether to park until a day of landings has passed, drop the task, or accept a shorter span.
- 12-19 11:38 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 11:38 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 11:38 settle by ly:RELAY: batched the held-turn notice #9932 of ly:dobby-reexec-hol-followup-ef7bb3:darn, because an answerer works on its question #9931
- 12-19 11:37 settle by ly:RELAY: started an answerer for question #9931 from ly:dobby-reexec-hol-followup-ef7bb3:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 11:34 run-start by ly:DOBBY: started the run's first pass
- 12-19 11:26 board-write by ly:orch: changed T19 dobby-reexec-hol-followup-ef7bb3: released, status draft → none, because Operator 2026-12-19: release E4.
- 12-19 11:25 board-write by ly:orch: changed T19 dobby-reexec-hol-followup-ef7bb3: depends_on, because It measures the hold lines that task adds, and both touch internal/dobbyengine.
- 12-19 11:25 board-write by ly:orch: changed T19 dobby-reexec-hol-followup-ef7bb3: recipe none → darn, touches, because Operator 2026-12-19: release E4; it reads the hold lines dobby-reexec-hold-bound adds.
- 12-19 11:25 board-write by ly:orch: changed T19 dobby-reexec-hol-followup-ef7bb3: handle E4 → T19, kind note → task, status none → draft
- 12-19 11:25 board-write by ly:orch: changed E4 dobby-reexec-hol-followup-ef7bb3: triage_skip, because Operator 2026-12-19: release E4.
- 12-19 11:13 board-write by ly:triage: changed E4 dobby-reexec-hol-followup-ef7bb3: triage_skip, because E4 measures a day of hold log lines that do not exist yet; a darn run started when its waits land would find no data (triage rule: not for now).
- 12-19 11:12 board-write by operator: created E4 dobby-reexec-hol-followup-ef7bb3 (note)

## anchor-root-fallback

- 12-19 12:14 landing by ly:DOBBY: anchor-root-fallback: landed as 85482dfca3f3
- 12-19 10:56 run-start by ly:DOBBY: started the run's first pass
- 12-19 10:56 board-write by ly:orch: changed T15 anchor-root-fallback: depends_on, because deps audit: its lymcwd, fabricengine and loomcli paths share none with tent-policy-agent-cache
- 12-19 09:48 board-write by ly:triage: changed T15 anchor-root-fallback: released, status draft → none, because release of the triage task made from note anchor-root-fallback: a bug with no operator hold
- 12-19 09:48 board-write by ly:triage: changed T15 anchor-root-fallback: depends_on, because the triage line names the wait of note anchor-root-fallback on tent-policy-agent-cache
- 12-19 09:48 board-write by ly:triage: changed T15 anchor-root-fallback: handle B1 → T15, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because triage of note anchor-root-fallback alone: a bug note becomes a darn task, solid for a change to anchor resolution and pair creation

## tenter-bytes-notice-names-no-run

- 12-19 12:10 landing by ly:DOBBY: tenter-bytes-notice-names-no-run: landed as 6ff74f0f3627
- 12-19 12:10 board-write by operator: removed T8 tenter-bytes-notice-names-no-run
- 12-19 11:01 settle by ly:RELAY: relayed ly:orch's answer to question #9884 to ly:tenter-bytes-notice-names-no-run:darn, because the orch answered the forward of the question
- 12-19 11:01 settle by ly:orch: decision add: Scope: sender, start id and shared file; no daily cap, because Tenter already writes one session_bytes event per start, which is what the entry asked for, so a per-day cap goes beyond the entry and changes a stated behaviour; per-start attribution needs a tenter release, so it waits for its own note rather than this run.
- 12-19 11:01 settle by ly:RELAY: handed question #9884 on to ly:orch, because the answerer escalated: The records do not settle the scope darn asks to have recorded. Three of the cases for handing on apply. 1. Design choice left open. The decision record's Scope and Decisions sections are empty. The entry's Idea says "send one notice per start rather than one per overrun". Darn reports that tenter already writes one session_bytes event per start, so its item 3, one line per destination per UTC day for session_bytes and daily_bytes, goes further than the entry. It also changes a stated behaviour: internal/dobbyengine/doc.go says "A destination gets one line for each session_bytes and daily_bytes event", and tenterbudget_test.go asserts that a second start's session_bytes event that day sends its own line. 2. Scope change. The entry's Idea asks for the strand or run slug and hub in the notice, sent only to the orch of the hub whose start it is. Darn says that needs a tenter release plus a lym bump, and proposes to deliver only the reading dobby's hub, the start id and the events file, moving attribution and routing to a board note. Neither the entry nor the record allows that split. 3. View across repositories and accounts. The claim about what tenter v0.13.1 stamps on events and what its policy path accepts, and the need for a tenter release, lie outside this run's records. I did not verify them. Darn's plan for the orch to decide on: (1) name the dobby's program as sender on relay forwards of lines the dobby hands in process, which have no Item.Sender; (2) the budget line names the hub whose dobby read it, the tenter start id and the events file, and says every hub on the policy shares that file; (3) cap session_bytes and daily_bytes lines at one per destination per UTC day, counting later events in the dobby's log and naming the count in the next day's line; (4) a board note for a tenter caller-set label and lym-side attribution and routing, with no dependency on this run.
- 12-19 11:01 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 11:01 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 11:01 settle by ly:RELAY: batched the held-turn notice #9886 of ly:tenter-bytes-notice-names-no-run:darn, because an answerer works on its question #9884
- 12-19 11:00 settle by ly:RELAY: started an answerer for question #9884 from ly:tenter-bytes-notice-names-no-run:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 10:56 run-start by ly:DOBBY: started the run's first pass
- 12-19 10:56 board-write by ly:orch: changed T8 tenter-bytes-notice-names-no-run: depends_on, because deps audit: no shared path with tent-policy-agent-cache or tent-session-bytes-overrun, and its dobbyengine change needs nothing they make

## tent-session-bytes-overrun

- 12-19 11:35 landing by ly:DOBBY: tent-session-bytes-overrun: landed as 40d222bc3666
- 12-19 11:14 settle by ly:DOBBY: the stall idle-Darn-Write-1797673404 ended after the dobby's nudge #9864 to ly:tent-session-bytes-overrun:darn
- 12-19 11:13 settle by ly:RELAY: relayed ly:orch's answer to question #9909 to ly:tent-session-bytes-overrun:darn, because the orch answered the forward of the question
- 12-19 11:13 settle by ly:orch: decision add: Budget folds into tent-policy-agent-cache; this run lands docs only, because v0.16.0 carries all of tent-policy-agent-cache's fixture changes, so copying it here is that task's half-done D1 and breaks every tented start without its cache code; cutting a v0.13.2 was already dropped, and the budget reaches main in the same landing that copies the fixture.
- 12-19 11:12 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 11:12 settle by ly:RELAY: handed question #9909 on to ly:orch, because the answerer escalated: The run's records do not settle this, and three of the hand-on cases hold: an open design choice, a change of scope, and a need for a view across runs. The latest decision record entry, "Added after Discussion (parent, 2026-12-19): Bump to the next tenter release, not v0.13.2", says the run bumps go.mod "to the release ten:orch cuts with the lym-agent fixture's session_bytes at 1048576 (asked as v0.15.1), not to v0.13.2". It does not cover that release being v0.16.0, or v0.16.0 carrying the other tent-policy-agent-cache fixture changes that the asker reports (not checked here: it needs tenter's repository). - Option (a), cutting v0.13.2, reverses that entry, whose rationale is that a v0.13.2 tag on an old branch "would leave loomyard behind tenter's current releases". - Option (b) drops the go.mod bump and policy edit that the record's two entries put in this run, folds the budget into T6 and changes T6's dependency on this run. - Whether ten:orch can still cut v0.15.1, or another release with only the session_bytes change on top of v0.15.0, is tenter-side state that the records do not hold. The orch may want to check this as option (c). The asker's commit 4456baa8d holds the policy, test and docs edits and is waiting on this choice of tag.
- 12-19 11:12 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 11:12 settle by ly:RELAY: started an answerer for question #9909 from ly:tent-session-bytes-overrun:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 11:11 settle by ly:orch: hold lift, because The tenter release the hold waited for, v0.16.0 with session_bytes 1048576, is tagged.
- 12-19 10:56 settle by ly:orch: decision add: Bump to the next tenter release, not v0.13.2, because ten:orch moved past v0.13 without the fixture change; a v0.13.2 tag on an old branch would leave loomyard behind tenter's current releases.
- 12-19 10:43 settle by ly:orch: hold: waiting for tenter v0.13.2 tag from ten:orch (#9796), because The run cannot proceed until the tag exists; holding stops idle turns
- 12-19 10:42 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 10:42 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 10:25 settle by ly:RELAY: batched the held-turn notice #9866 of ly:tent-session-bytes-overrun:darn, because its last question was answered at 2026-12-19T09:42:09Z and it has posted nothing since
- 12-19 09:44 settle by ly:RELAY: batched the held-turn notice #9807 of ly:tent-session-bytes-overrun:darn, because its last question was answered at 2026-12-19T09:42:09Z and it has posted nothing since
- 12-19 09:42 settle by ly:RELAY: relayed ly:orch's answer to question #9791 to ly:tent-session-bytes-overrun:darn, because the orch answered the forward of the question
- 12-19 09:42 settle by ly:orch: decision add: Budget change rides on a tenter v0.13.2 fixture, because Option (a): the pin test stays honest, T5 lands before T6 which depends on it, and T6's later bump takes tenter main, which carries the same figure.
- 12-19 09:41 settle by ly:RELAY: handed question #9791 on to ly:orch, because the answerer escalated: The records do not answer this. The decision record of tent-session-bytes-overrun has only a Goal; its Scope, Decisions and Constraints are empty, it has no "Added after Discussion" entry, and the run has no plan. The board entry says only that "a fix sets the budget from what a tented session sends in a normal run, or names why the overrun is expected and harmless"; it names no figure and no route. Four hand-on cases hold. The choice between a tenter fixture change with a release, carrying the budget change on tent-policy-agent-cache (T6), or another figure or route is a design choice the record leaves open. Option (a) widens the run's scope into the tenter hub (the entry's touches are internal/tenting/agentpolicy and docs/tenter-network.md). Option (b) changes T6's D9 "budgets unchanged", which needs a view across runs. The asker also wants the answer recorded with `lym loom decision add`, and the answerer records no decision. Asker's findings, not verified here: the overruns come from tented .NET restores on cs (about 1.9k sent on each of 16 parallel CONNECTs), and it proposes session_bytes 1048576; TestAgentPolicy_MatchesTenterLymAgentTestData pins grants.yaml to tenter's fixture at the go.mod version (v0.13.1), and every tenter tag through v0.15.0 says 16384.
- 12-19 09:41 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 09:37 run-start by ly:DOBBY: started the run's first pass

## peer-approve-hubs-slots

- 12-19 11:34 landing by ly:DOBBY: peer-approve-hubs-slots: landed as d9be30dfa759
- 12-19 11:01 settle by ly:RELAY: relayed ly:orch's answer to question #9885 to ly:peer-approve-hubs-slots:darn, because the orch answered the forward of the question
- 12-19 11:01 settle by ly:orch: decision add: Approve's default slots: shown and confirmed, never silent, because Every source of a default can still be 1 or 2 and silently cut a farm that ran 8 gates, which the finding forbids; showing the figure for confirmation and refusing a silent non-interactive default closes that, and the retired setting is the figure the farm actually ran on. One Command() subtree per module is the repository's CLI pattern. Not re-admitting a declined hub keeps the operator's earlier answer.
- 12-19 11:01 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 11:01 settle by ly:RELAY: handed question #9885 on to ly:orch, because the answerer escalated: The question asks a design choice the record leaves open, and I am in doubt about the choice made. The entry says an approve with no `--slots` "takes the machine's own slot capacity, the figure the farm sized its pool from before the peer link," and "record the chosen figure as a decision". It names no replacement source, and the decision record's Decisions section is empty. Before 1c88a7589 that figure was `gate.farm.slots`, else two per 16 hardware threads. The committed choice (57cbf65b5), the largest `gate.slots` of the live hubs, is a different setting: the hub's own gate concurrency, whose template default is 2 (internal/gateslot/template.yaml). It may therefore still give the cut the Finding warns of ("a default of 1 or 2 slots would silently cut a farm that ran 8 gates to 1 or 2"). docs/research/peer-machines-live-trial.md says the 8 slots match the farm link Septim served before the peer link. At least one other source exists: a machine file may still hold the retired `gate.farm.slots`, which loads with a warning (internal/gateslot/config.go). Whether to read it, use `gate.slots`, or take another figure (for example require `--slots`) is for the orch. The two smaller calls (the `internal/versioncli` module, and the empty `--hubs` answer leaving out hubs declined before) were given for the record only. The entry asks for `lym version` to be proved by rows in the `internal/peercli` tables, so the first departs from that line and the orch should see it.
- 12-19 11:01 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 11:01 settle by ly:RELAY: started an answerer for question #9885 from ly:peer-approve-hubs-slots:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 10:50 run-start by ly:DOBBY: started the run's first pass
- 12-19 10:50 board-write by ly:orch: changed T7 peer-approve-hubs-slots: released, status draft → none, because Release left undone when the operator stopped the call; a clear bug fix from the R2 trial
- 12-19 10:42 board-write by ly:orch: created T7 peer-approve-hubs-slots (task), because R2 (c854015eb) found the hub-less approve and low default slots; the operator called the setup a knot; full auto files it at once

## dobby-reexec-hold-bound

- 12-19 11:28 landing by ly:DOBBY: dobby-reexec-hold-bound: landed as 0809ebc3433a
- 12-19 11:12 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 11:12 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 11:12 settle by arbiter: circling continue: Code-Bouncer round 1, because Arbiter rulings at the round-1 decision escalation, scope closed. F1: keep the per-deploy bound in the diff (the Idea measures and bounds the hold that stands after a deploy); the fixer rewords doc.go:50, the reexecHoldBound and holdsPassesForReexec doc comments and the summary's five-minute-at-most claim to say a further deploy or a failed stat during a hold ends it and starts a fresh bound, and adds the passes_test.go row with one false reading at minute four. F2: accept the one-morning estimate as the measurement, since it shows holds of 5 to 10 minutes that cost runs real time; the fixer adds one sentence to the summary's Why five minutes section saying the figures cover one morning, not a day; a board note follows up a day's measurement from the new log lines.
- 12-19 10:50 run-start by ly:DOBBY: started the run's first pass
- 12-19 10:50 board-write by ly:orch: changed T12 dobby-reexec-hold-bound: released, status draft → none, because Operator: E2 can be taken
- 12-19 10:50 board-write by ly:orch: changed T12 dobby-reexec-hold-bound: recipe none → darn, touches, triage_skip, because Operator: E2 can be taken
- 12-19 10:50 board-write by ly:orch: changed T12 dobby-reexec-hold-bound: handle E2 → T12, kind note → task, status none → draft

## tent-policy-lag-claude-notice

- 12-19 11:06 landing by ly:DOBBY: tent-policy-lag-claude-notice: landed as 989001895953
- 12-19 11:06 board-write by operator: removed T4 tent-policy-lag-claude-notice
- 12-19 10:34 board-write by ly:orch: changed T4 tent-policy-lag-claude-notice: depends_on, because Both change internal/tenting and its shipped agent policy; T6 rewrites that policy
- 12-19 10:34 run-start by ly:DOBBY: started the run's first pass
- 12-19 10:34 board-write by ly:orch: changed T4 tent-policy-lag-claude-notice: released, status draft → none, because Full auto: settled findings with a narrow change, released at once
- 12-19 10:34 board-write by ly:orch: created T4 tent-policy-lag-claude-notice (task), because Open findings of trial-step3-rer-c9a015-decisions (515d574d5), settled at full auto: the orch writes sandbox policy and the operator approves, so the orch must learn a lag; a notice on every call is noise

## E2 tenter-start-label-attribution

- 12-19 11:05 board-write by ly:orch: changed E2 tenter-start-label-attribution: triage_skip, because Triage escalation: the lym half needs a tenter flag that no release has yet; asked of ten:orch, so the note waits on work outside this hub.

## farm-probe-wsl-o-followup-c9700c

- 12-19 10:58 landing by ly:DOBBY: farm-probe-wsl-o-followup-c9700c: landed as afbe0439bf92
- 12-19 10:58 board-write by operator: removed T11 farm-probe-wsl-o-followup-c9700c
- 12-19 10:48 run-start by ly:DOBBY: started the run's first pass
- 12-19 10:47 board-write by ly:orch: changed T11 farm-probe-wsl-o-followup-c9700c: released, status draft → none, because Full auto: a mechanical recording fix, released to start after T17
- 12-19 10:47 board-write by ly:orch: changed T11 farm-probe-wsl-o-followup-c9700c: depends_on, because The file and its sources.yaml entry land with T17
- 12-19 10:47 board-write by ly:orch: changed T11 farm-probe-wsl-o-followup-c9700c: recipe none → darn, touches, triage_skip, because Promoted from E4 with the real recording in its body
- 12-19 10:47 board-write by ly:orch: changed T11 farm-probe-wsl-o-followup-c9700c: handle E4 → T11, kind note → task, status none → draft
- 12-19 10:46 board-write by ly:orch: changed E4 farm-probe-wsl-o-followup-c9700c: body, because The orch recorded the output on Septim through the operator-opened link, so the note holds the real bytes
- 12-19 10:36 board-write by ly:triage: changed E4 farm-probe-wsl-o-followup-c9700c: triage_skip, because Note farm-probe-wsl-o-followup-c9700c: triage-rules Making a task, work waiting on another machine gets a triage_skip.
- 12-19 10:36 board-write by operator: created E4 farm-probe-wsl-o-followup-c9700c (note)

## F1 recurring-friction-one-entry

- 12-19 10:50 board-write by ly:orch: removed F1 recurring-friction-one-entry, because Operator: the board is a list of tasks and notes, never a friction log

## F2 bench-tier-time-b4678b-decisions

- 12-19 10:50 board-write by ly:orch: removed F2 bench-tier-time-b4678b-decisions, because Operator: F2 can be taken. Finding 1 folded into T3 gate-report-slowest-tests; 2 dropped, since no run waits for a quiet machine; 3 is covered by T9 gatecli-test-cost-cut, T10 farmlive-release-only and the landed farmlive-test-sleep, and the gate baseline check catches cmd/lym; 4 dropped as not needed for gate speed

## farm-probe-wsl-only-on-wsl

- 12-19 10:48 landing by ly:DOBBY: farm-probe-wsl-only-on-wsl: landed as 57c226c714c4
- 12-19 10:36 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 10:36 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 10:35 settle by arbiter: circling continue: Code-Bouncer round 1, because Arbiter ruling on F1: keep the rebuilt septim-osrelease bytes (6.6.87.2-microsoft-standard-WSL2, the Septim kernel release the operator recorded on 2026-11-29 in the version lines of septim-mounts and septim-wsl.conf) and correct its sources.yaml entry so command and date describe how and when it was rebuilt, not a run of cat /proc/sys/kernel/osrelease; a real recording from Septim is left to a follow-up note. F2 was fixed in round 1; F3-F7 fixes go to the next round's review.
- 12-19 10:11 run-start by ly:DOBBY: started the run's first pass
- 12-19 10:11 board-write by ly:orch: changed T17 farm-probe-wsl-only-on-wsl: released, status draft → none, because Full auto: a clear bug with a named fix, released at once
- 12-19 10:11 board-write by ly:orch: created T17 farm-probe-wsl-only-on-wsl (task), because Operator hit it on Neve (Kubuntu) during R2 step 1; a full-auto bug goes straight to a task

## dobby-pass-pause-gate

- 12-19 10:42 landing by ly:DOBBY: dobby-pass-pause-gate: landed as 0d862c4088d3
- 12-19 10:32 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 10:32 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-2
- 12-19 10:31 settle by arbiter: circling accept: Code-Bouncer round 2, because Ruling F1: the pass gate's narrowing to the catch-up and verdict fetches stays accepted as a gap, as ruling arbiter-r1-ed4690 already decided; board task dobby-pass-gate-remaining-calls and note dobby-pass-pause-followup-ed4690 carry the remaining calls. The ruling leaves no fixer work. Round 2 is at the hard cap with no BLOCKING finding, a judge verdict of CONVERGED, no refusal and no red live gate, so the segment is accepted.
- 12-19 10:12 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 10:11 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 10:11 settle by arbiter: circling continue: Code-Bouncer round 1, because Ruling F1: the pass gate's narrowing to the catch-up and verdict fetches is accepted as a gap; the board task dobby-pass-gate-remaining-calls already carries the remaining calls, and a follow-up note takes the other unheld calls the change description lists. The ruling leaves no fixer work. Continue because the round's judge verdict is CONTINUE on three gating MEDIUM design findings (F3, F4, F6) whose round-1 fixes are still unreviewed, which round 2's focus targets.

## peer-machines-live-trial

- 12-19 10:42 landing by ly:DOBBY: peer-machines-live-trial: landed as c854015eb968
- 12-19 10:26 settle by ly:RELAY: closed the user note step-peer-machines-live-e65dc38c, because the run moved on from where its agent asked for the operator's step
- 12-19 10:26 settle by ly:RELAY: closed the user note step-peer-machines-live-862009c9, because the run moved on from where its agent asked for the operator's step
- 12-19 10:26 settle by ly:RELAY: closed the user note step-peer-machines-live-77bf6d4b, because the run moved on from where its agent asked for the operator's step
- 12-19 10:23 settle by ly:orch: decision add: Step 4 revoke runs after all, because The operator had run the revoke and pasted the wrong output first.
- 12-19 10:23 settle by ly:orch: decision add: Step 4 revoke dropped, because The operator kept neve approved on Septim with 8 slots so the farm keeps serving the hub's gates; the revoke path stays covered by the fake-based tests only.
- 12-19 10:17 settle by ly:RELAY: batched the held-turn notice #9856 of ly:peer-machines-live-trial:darn, because its last question was answered at 2026-12-19T10:16:42Z and it has posted nothing since
- 12-19 10:16 settle by ly:RELAY: relayed ly:orch's answer to question #9852 to ly:peer-machines-live-trial:darn, because the orch answered the forward of the question
- 12-19 10:16 settle by ly:RELAY: handed question #9852 on to ly:orch, because the answerer escalated: The question asks for a step only the operator can take: revoking the peer on Septim. The run's board entry says "The operator runs the steps on Septim from a host shell", and its step 4 is "Revoke the peer on Septim and check that Neve's next `--host farm` gate call is refused with its way forward." The asker (darn) reports step 3 done and waits for mail when the revoke is done, then makes the one refused --host farm call from Neve.
- 12-19 10:16 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 10:16 settle by ly:RELAY: filed the user note step-peer-machines-live-862009c9 for peer-machines-live-trial, because a run agent asked for a step only the operator can take, and the board holds it until the run moves on
- 12-19 10:16 settle by ly:RELAY: started an answerer for question #9852 from ly:peer-machines-live-trial:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 10:15 settle by ly:RELAY: relayed ly:orch's answer to question #9844 to ly:peer-machines-live-trial:darn, because the orch answered the forward of the question
- 12-19 10:15 settle by ly:RELAY: handed question #9844 on to ly:orch, because the answerer escalated: The question asks for a step only the operator can take: an approval on Septim, run from a shell outside any lym session. The entry says "The operator runs the steps on Septim from a host shell" (## Cap), and step 2 (## Steps) has the peers approved on both sides. The asker reports that Septim's approval of neve named no hub, so its tier 1 call of step 3 was refused before any run.
- 12-19 10:15 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 10:15 settle by ly:RELAY: filed the user note step-peer-machines-live-77bf6d4b for peer-machines-live-trial, because a run agent asked for a step only the operator can take, and the board holds it until the run moves on
- 12-19 10:14 settle by ly:RELAY: started an answerer for question #9844 from ly:peer-machines-live-trial:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 09:53 settle by ly:RELAY: batched the held-turn notice #9837 of ly:peer-machines-live-trial:darn, because its last question was answered at 2026-12-19T09:52:14Z and it has posted nothing since
- 12-19 09:52 settle by ly:RELAY: relayed ly:orch's answer to question #9829 to ly:peer-machines-live-trial:darn, because the orch answered the forward of the question
- 12-19 09:51 settle by ly:RELAY: handed question #9829 on to ly:orch, because the answerer escalated: The question asks for steps only the operator can take, at a host shell on Neve and on Septim. The entry's Cap has the operator run the Septim steps "from a host shell", Step 1 leaves the root steps to the operator "by hand", and the writer's session refuses the peer verbs that Steps 1, 2 and 4 need on Neve. Ask the operator to: (1) On Neve, run `lym peer start`, record its mode, SSH port and each missing root step, take those steps, and run it again until it names none. (2) On Septim under WSL2, do the same, run the own-user start probe and record each of its named checks. (3) Approve the peers on both sides with `lym peer offer` and `lym peer approve` (`lym peer join septim` on Neve named `lym peer approve neve` on Septim), and send the writer `lym peer list` from Septim. After Neve's list shows Septim's hub and linked, the writer runs Step 3, then the operator revokes on Septim for Step 4 and the writer runs the refused call. The fallback the writer offers, committing a report of the state reached and stopping there, is not stated by the record, so it is also for the orch or operator to decide. The writer also reports that `lym version`, which the entry's Machines section names for the WSL2 check, is an unknown command on Neve, so the operator or orch needs to say which verb replaces it.
- 12-19 09:51 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 09:51 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 09:51 settle by ly:RELAY: filed the user note step-peer-machines-live-e65dc38c for peer-machines-live-trial, because a run agent asked for a step only the operator can take, and the board holds it until the run moves on
- 12-19 09:51 settle by ly:RELAY: batched the held-turn notice #9830 of ly:peer-machines-live-trial:darn, because an answerer works on its question #9829
- 12-19 09:51 settle by ly:RELAY: started an answerer for question #9829 from ly:peer-machines-live-trial:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 09:48 board-write by ly:orch: changed T12 peer-machines-live-trial: recipe none → darn, touches, triage_skip, because Trial report lands under docs/research.
- 12-19 09:47 run-start by ly:DOBBY: started the run's first pass
- 12-19 09:47 board-write by ly:orch: changed T12 peer-machines-live-trial: released, status draft → none, because Operator said go; R note runs as a task.
- 12-19 09:47 board-write by ly:orch: changed T12 peer-machines-live-trial: handle R2 → T12, kind note → task, status none → draft
- 12-19 09:47 board-write by ly:orch: changed R2 peer-machines-live-trial: parked, because The operator is home with Septim and said go (2026-12-19).

## run-scripts-in-repo-language

- 12-19 10:31 landing by ly:DOBBY: run-scripts-in-repo-language: landed as 98be4f72af6a
- 12-19 10:06 settle by ly:RELAY: dropped the run-watch item of run-scripts-in-repo-language, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-19 10:06 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 10:06 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 10:06 settle by arbiter: circling continue: Code-Bouncer round 1, because Arbiter ruling on F6: option (b). The board entry refuses only an interpreter of a language the repository does not use, read from what lym knows (its scoper row); on a hub whose row lists no source extension (the none row) lym knows no language, so add no foreign-script row there, keeping every interpreter, perl, ruby and php included, and add a TestRows_PatternsDenyAndAllow row for it. F1 and F2 are verified closed.

## git-call-census

- 12-19 10:23 landing by ly:DOBBY: git-call-census: landed as 86bc945a08a9
- 12-19 10:23 board-write by operator: removed T7 git-call-census
- 12-19 10:16 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-19 10:16 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-19 10:15 settle by arbiter: circling accept: Code-Bouncer round 1, because Arbiter ruling on F4 (decision): keep 528fa1c38, the clihelp nil-args fix, with its test from 1dd1c3000. It is a narrow, correct fix that no production caller reaches (all pass explicit lists), now pinned by a red-checked test, and the report's Method rests on it. The ruling leaves no fixer work (F7 is already fixed), the round holds no BLOCKING finding and its live gate is green.
- 12-19 09:45 settle by ly:RELAY: relayed the answerer's answer to question #9810 to ly:git-call-census:darn, because the answerer answered within the run's records
- 12-19 09:45 settle by ly:RELAY: started an answerer for question #9810 from ly:git-call-census:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 09:41 board-write by ly:orch: changed T7 git-call-census: released, status draft → none, because Full auto: research task in the fast-lane gate-speed project, on the operator's question.
- 12-19 09:41 board-write by ly:orch: created T7 git-call-census (task), because The operator asked for a smarter way than thousands of git processes; the fix depends on which commands dominate, which no record states.

## trial-step3-rer-c9a015-decisions

- 12-19 10:18 landing by ly:DOBBY: trial-step3-rer-c9a015-decisions: landed as 515d574d5783
- 12-19 09:59 settle by ly:RELAY: closed the user note step-trial-step3-rer-c9-531fcad3, because the run moved on from where its agent asked for the operator's step
- 12-19 09:47 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 09:46 settle by ly:orch: hold lift, because The operator approved local_tcp: allow in the cs, lyt and sbone tents.
- 12-19 09:45 settle by ly:RELAY: relayed ly:orch's answer to question #9804 to ly:trial-step3-rer-c9a015-decisions:darn, because the orch answered the forward of the question
- 12-19 09:44 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 09:44 settle by ly:orch: hold: waits for the operator's lym tenter approve of cs's local_tcp: allow, because cs's approved grants still deny local_tcp, so the trial would fail to bind.
- 12-19 09:44 settle by ly:RELAY: handed question #9804 on to ly:orch, because the answerer escalated: The question asks for a step only the operator can take: editing cs's approved policy outside the run's worktree and approving it with `lym tenter approve` from a host shell. The policy /home/knatte/Code/lym-csharp-LYMHUB/_bolt/_tenter/grants.yaml still holds `local_tcp: deny` at line 466, and commit e9d520791 says each hub must set `allow` there and approve it, so step 3 rerun before that would be expected to fail as before.
- 12-19 09:44 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 09:44 settle by ly:RELAY: filed the user note step-trial-step3-rer-c9-531fcad3 for trial-step3-rer-c9a015-decisions, because a run agent asked for a step only the operator can take, and the board holds it until the run moves on
- 12-19 09:43 settle by ly:RELAY: started an answerer for question #9804 from ly:trial-step3-rer-c9a015-decisions:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 09:41 run-start by ly:DOBBY: started the run's first pass
- 12-19 09:40 board-write by ly:orch: changed T4 trial-step3-rer-c9a015-decisions: released, status draft → none, because Full auto: release the trial rerun now that tent-local-tcp-blocks-vstest landed.
- 12-19 09:40 board-write by ly:orch: changed T4 trial-step3-rer-c9a015-decisions: recipe none → darn, touches, because R1 became a task now its blocker landed.
- 12-19 09:40 board-write by ly:orch: changed T4 trial-step3-rer-c9a015-decisions: handle R1 → T4, kind note → task, status none → draft

## farmlive-test-sleep

- 12-19 10:17 landing by ly:DOBBY: farmlive-test-sleep: landed as d86250301c9a
- 12-19 09:47 settle by ly:RELAY: relayed the answerer's answer to question #9826 to ly:farmlive-test-sleep:darn, because the answerer answered within the run's records
- 12-19 09:47 settle by ly:RELAY: started an answerer for question #9826 from ly:farmlive-test-sleep:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 09:37 run-start by ly:DOBBY: started the run's first pass
- 12-19 09:32 board-write by ly:orch: changed T16 farmlive-test-sleep: released, status draft → none, because Full auto: a P2 test cut, scoped to one package.
- 12-19 09:31 board-write by ly:orch: created T16 farmlive-test-sleep (task), because The operator asked why test time barely falls; the gate report's package costs name this package among the largest.

## U4 step-peer-machines-live-862009c9

- 12-19 10:16 board-write by ly:triage: changed U4 step-peer-machines-live-862009c9: triage_skip, because user note: the entry types rule makes it never a task, and its step (lym peer revoke) is the operator's

## U3 step-peer-machines-live-77bf6d4b

- 12-19 10:15 board-write by ly:triage: changed U3 step-peer-machines-live-77bf6d4b: triage_skip, because board entry-types: type user is never a task; triage rules: skip a note that needs the operator.

## U2 step-peer-machines-live-e65dc38c

- 12-19 09:51 board-write by ly:triage: changed U2 step-peer-machines-live-e65dc38c: triage_skip, because board entry-types: a user note is never a task; the step needs the operator.

## answerer-records-decision

- 12-19 09:49 landing by ly:DOBBY: answerer-records-decision: landed as ede59689a073
- 12-19 09:49 board-write by operator: removed T10 answerer-records-decision
- 12-19 09:45 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 09:45 settle by ly:orch: resume, because Baseline raised for relayengine's one hub-backed decide test; rerun Finalize.
- 12-19 09:45 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 09:45 settle by ly:orch: goto Finalize, because Baseline raised for the one broad hub-backed test the answerer's decide path needs.
- 12-19 09:45 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 09:45 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 09:43 settle by lym: driver landing-rerun at blocked of Finalize: a landing halt of a transient kind, the first of its row's visit and short of the row's knock-off: re-run the landing once
- 12-19 09:43 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind

## U2 approve-local-tcp-sandboxes

- 12-19 09:46 board-write by ly:orch: removed U2 approve-local-tcp-sandboxes, because The operator approved all three.
- 12-19 09:45 board-write by ly:orch: changed U2 approve-local-tcp-sandboxes: body, because The operator approves from a terminal of their own, not inline.
- 12-19 09:45 board-write by ly:triage: changed U2 approve-local-tcp-sandboxes: triage_skip, because note U2 holds type user, which lym board entry-types never makes a task
- 12-19 09:44 board-write by ly:orch: created U2 approve-local-tcp-sandboxes (note), because lym tenter approve needs the operator's terminal; the trial rerun waits on it.

## U1 step-trial-step3-rer-c9-531fcad3

- 12-19 09:44 board-write by ly:triage: changed U1 step-trial-step3-rer-c9-531fcad3: triage_skip, because triage of step-trial-step3-rer-c9-531fcad3: entry-types makes a user note never a task

## T3 hub-templates-loomcli

- 12-19 09:41 board-write by ly:orch: removed T3 hub-templates-loomcli, because Overtaken by 2fe07ecf7 and 7aa097684; run cancelled.
- 12-19 09:41 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 09:41 settle by ly:orch: cancel --remove, because Overtaken: 2fe07ecf7 and 7aa097684 already moved this package's tests onto shared hubforge templates; the orch filed the task without checking.
- 12-19 09:41 board-write by operator: changed T3 hub-templates-loomcli: status running · Code-Burler-Review → draft
- 12-19 09:31 run-start by ly:DOBBY: started the run's first pass
- 12-19 09:31 board-write by ly:orch: changed T3 hub-templates-loomcli: released, status draft → none, because Full auto: a P2 test cut, scoped to one package.
- 12-19 09:30 board-write by ly:orch: created T3 hub-templates-loomcli (task), because The operator asked why test time barely falls; the gate report's package costs name this package among the largest.

## T9 hub-templates-boardengine

- 12-19 09:41 board-write by ly:orch: removed T9 hub-templates-boardengine, because Overtaken by 2fe07ecf7 and 7aa097684; run cancelled.
- 12-19 09:41 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 09:40 board-write by operator: changed T9 hub-templates-boardengine: status running · Darn-Write → draft
- 12-19 09:40 settle by ly:RELAY: batched the held-turn notice #9786 of ly:hub-templates-boardengine:darn, because its last question was answered at 2026-12-19T09:39:13Z and it has posted nothing since
- 12-19 09:39 settle by ly:RELAY: relayed ly:orch's answer to question #9772 to ly:hub-templates-boardengine:darn, because the orch answered the forward of the question
- 12-19 09:37 settle by ly:RELAY: handed question #9772 on to ly:orch, because the answerer escalated: The question asks to choose between narrowing hub-templates-boardengine to parts (a) and (c) and closing it as overtaken. That is a design choice the record leaves open: the Scope and Decisions sections of decision-record.md are empty, and neither it nor the board entry says what to do if the work has already landed. It also needs an orch call on the board (closing the entry, and the same for hub-templates-battencli and hub-templates-fabriccli, which are other runs' entries). Facts checked for the orch: commit 2fe07ecf7 (2026-12-18) predates the entry (created 2026-12-19), added internal/boardengine/hubtemplates_integration_test.go, and reports boardengine git processes falling from 5,773 to 5,197, short of its target of 1,100 fewer, with the remaining per-test hubs listed as having one user or needing a second clone. The entry's goal still reads "Cut the git processes `internal/boardengine`'s tests start by copying their start hubs from shared `internal/hubforge` templates". Part (c) would move tests from package boardengine to boardengine_test behind export_test hooks; the entry neither asks for nor rules out that move. The savings estimates in (a) and (c) and the latest package_costs row were not checked.
- 12-19 09:37 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 09:37 settle by ly:RELAY: started an answerer for question #9772 from ly:hub-templates-boardengine:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 09:31 board-write by ly:orch: changed T9 hub-templates-boardengine: released, status draft → none, because Full auto: a P2 test cut, scoped to one package.
- 12-19 09:31 board-write by ly:orch: created T9 hub-templates-boardengine (task), because The operator asked why test time barely falls; the gate report's package costs name this package among the largest.

## bench-tier-times-neve-septim

- 12-19 09:41 landing by ly:DOBBY: bench-tier-times-neve-septim: landed as 0bcba8d7586c

## T7 hub-templates-battencli

- 12-19 09:41 board-write by ly:orch: removed T7 hub-templates-battencli, because Overtaken by 2fe07ecf7; run cancelled.
- 12-19 09:39 settle by ly:RELAY: relayed ly:orch's answer to question #9762 to ly:hub-templates-battencli:darn, because the orch answered the forward of the question
- 12-19 09:39 board-write by operator: changed T7 hub-templates-battencli: status running · Darn-Write → draft
- 12-19 09:38 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 09:37 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 09:37 settle by ly:RELAY: handed question #9762 on to ly:orch, because the answerer escalated: The records do not say whether to drop this task or narrow it, so this is a design choice the record leaves open, and a narrower change or a drop alters the run's scope. I am not permitted to record the decision the asker requests. The decision record only repeats the board entry (support-log.md: "written from the board entry, with no interview"), and its Scope and Decisions sections are empty. What bears on the choice: the entry's Goal asks to cut battencli's git processes by copying shared hubforge templates. 6c4319841 (2026-12-18, an ancestor of the run's HEAD) already shares battencli's test hubs, lists the tests that keep their own builds, measures 9,345 -> 9,300 git calls, and says "its restructure goes no further here, and the remaining work on its code-under-test share is left open". Its ruling on F1 names task battencli-code-share-restructure as the carrier of that restructure. The entry was created 2026-12-19, after that commit. One difference from the asker's report: a grep of internal/battencli/hubtemplates_integration_test.go shows 8 registrations, not 9. I did not check the claim that every other test copies a template, nor the latest package_costs figures.
- 12-19 09:37 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 09:36 settle by ly:RELAY: started an answerer for question #9762 from ly:hub-templates-battencli:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 09:31 run-start by ly:DOBBY: started the run's first pass
- 12-19 09:31 board-write by ly:orch: changed T7 hub-templates-battencli: released, status draft → none, because Full auto: a P2 test cut, scoped to one package.
- 12-19 09:31 board-write by ly:orch: created T7 hub-templates-battencli (task), because The operator asked why test time barely falls; the gate report's package costs name this package among the largest.

## T15 hub-templates-fabriccli

- 12-19 09:41 board-write by ly:orch: removed T15 hub-templates-fabriccli, because Overtaken by 2fe07ecf7; run cancelled.
- 12-19 09:38 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 09:38 settle by ly:orch: cancel --remove, because Overtaken: 2fe07ecf7 and 7aa097684 already moved this package's tests onto shared hubforge templates; the orch filed the task without checking.
- 12-19 09:37 board-write by operator: changed T15 hub-templates-fabriccli: status running · Darn-Write → draft
- 12-19 09:37 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-19 09:37 settle by ly:RELAY: relayed ly:orch's answer to question #9761 to ly:hub-templates-fabriccli:darn, because the orch answered the forward of the question
- 12-19 09:36 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-19 09:36 settle by ly:RELAY: handed question #9761 on to ly:orch, because the answerer escalated: The run's records do not say whether to drop the task or which remaining builds to move. The question asks for a design choice the record leaves open, and for a decision to be recorded, which the answerer may not do. The entry's Goal says to cut fabriccli's test git processes "by copying their start hubs from shared `internal/hubforge` templates". The decision record holds that Goal, with its Scope and Decisions sections empty and no "Added after Discussion" entry. Checked in the run's worktree: - 2fe07ecf7 and 6c4319841 are both dated 2026-12-18, and the entry was created 2026-12-19T09:31:24Z and names neither. - 6c4319841's message lists the fabriccli tests that still build their own hub, each with a reason. It states "A pair build moves into a template only where at least three copies replace pair builds" and "A template exists only where several tests or steps copy it." The asker quotes this as "at least two copiers", which is not what the commit says for pair builds. - 6c4319841 also says fabriccli's target of a 500 git-process fall was missed as measured (measured fall 321). This bears on whether the entry is overtaken or asks for a further cut. - The asker's package_costs figures were not checked.
- 12-19 09:36 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-19 09:36 settle by ly:RELAY: started an answerer for question #9761 from ly:hub-templates-fabriccli:darn, because an answerer reads the run's records before its question reaches the orch
- 12-19 09:31 board-write by ly:orch: changed T15 hub-templates-fabriccli: released, status draft → none, because Full auto: a P2 test cut, scoped to one package.
- 12-19 09:31 board-write by ly:orch: created T15 hub-templates-fabriccli (task), because The operator asked why test time barely falls; the gate report's package costs name this package among the largest.

## cost-baseline-gate-noise-floor

- 12-19 09:39 landing by ly:DOBBY: cost-baseline-gate-noise-floor: landed as 052ec8f85e5d

## creel-machine-mail-link-gate

- 12-19 09:28 landing by ly:DOBBY: creel-machine-mail-link-gate: landed as 775fbf87df4f

## red-first-prose-only-pass

- 12-19 09:28 landing by ly:DOBBY: red-first-prose-only-pass: landed as ef6531132e53

## Events with no entry

- 12-20 09:24 board-write by operator: changed T3 lym-long-lived-heap-cut: depends_on; removed T17 test-cut-loom-plan
- 12-20 09:06 settle by ly:AUTONOMY: mailed ly:orch the triage item with its orch instruction, because the orch verdict of the item's row
- 12-20 09:04 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-20 09:04 settle by ly:AUTONOMY: started the triage agent ly:triage over beam-ready-own-squash-merge, move-declaration-verb, farm-vet-empty-cgo-tier1, farm-skew-refusal-way-forward, heddle-launch-lacks-file-entries, because the note-to-task row gives the module the line's notes
- 12-20 09:04 settle by ly:AUTONOMY: mailed ly:orch the intake item with its orch instruction, because the orch verdict of the item's row
- 12-20 09:02 settle by ly:AUTONOMY: started the intake agent ly:intake over #528, #527, #526, #525, #524, #523, because the intake row gives the module the timed intake
- 12-20 09:02 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-20 09:02 board-write by operator: changed T14 finalize-unrun-gate-escalation: depends_on; removed T34 test-fold-verifytree; removed T36 test-fold-preflightshed
- 12-20 08:58 settle by ly:triage: the triage agent settled its line: tasks made: `landing-batch-ke-followup-377eee` (`landing-batch-ke-followup-377eee`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `landing-batch-ke-followup-377eee`, because Made the lone enhancement note a darn task with profile solid, since it changes how landings reach the parent branch, set the five waits the line names and released it.
- 12-20 08:56 settle by ly:AUTONOMY: started the triage agent ly:triage over landing-batch-ke-followup-377eee, because the note-to-task row gives the module the line's notes
- 12-20 08:42 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-20 08:40 board-write by operator: changed T4 driftcli-repeats-engine-cases: depends_on; changed T3 lym-long-lived-heap-cut: depends_on; changed T38 farm-ram-root-from-memory: depends_on; changed T13 beam-orch-strand-unlisted-name: depends_on; changed T2 farm-vet-truncated-cgo-file: depends_on; removed T19 test-cut-cli-misc; removed T29 test-fold-runpusher; removed T31 test-fold-preflight
- 12-20 08:38 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-20 08:36 board-write by operator: changed T21 farm-gate-drops-update-files: depends_on; changed T41 gate-test-output-hint: depends_on; changed T14 finalize-unrun-gate-escalation: depends_on; changed T18 cost-finding-baseline-provenance: depends_on; removed T1 farm-refuses-during-deploy-gap
- 12-20 08:36 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-20 08:35 board-write by operator: removed T26 test-fold-tendercli; removed T30 test-fold-shedcli
- 12-20 08:26 board-write by operator: changed T34 test-fold-verifytree: depends_on; changed T3 lym-long-lived-heap-cut: depends_on; changed T41 gate-test-output-hint: depends_on; changed T14 finalize-unrun-gate-escalation: depends_on; changed T18 cost-finding-baseline-provenance: depends_on; changed T22 remove-card-ranged-references: depends_on; removed T6 stale-branch-baseline-halt
- 12-20 08:17 board-write by operator: removed T27 test-fold-heddleengine; removed T28 test-fold-hardencli
- 12-20 08:02 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-20 08:00 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-20 07:49 settle by ly:triage: the triage agent settled its line: tasks made: `farm-vet-truncated-cgo-file` (`farm-vet-truncated-cgo-file`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `farm-vet-truncated-cgo-file`, because Made the lone bug note a darn task with profile solid, since a trim racing a running build is a data risk, and released it waiting on test-cut-cli-misc, farm-ram-root-from-memory and finalize-unrun-gate-escalation, the last chained on the board's overlap notice for internal/gatecli.
- 12-20 07:48 settle by ly:AUTONOMY: started the triage agent ly:triage over farm-vet-truncated-cgo-file, because the note-to-task row gives the module the line's notes
- 12-20 07:48 board-write by operator: changed T21 farm-gate-drops-update-files: depends_on; changed T3 lym-long-lived-heap-cut: depends_on; removed T10 test-cut-gate-report
- 12-20 07:39 board-write by operator: removed T23 test-fold-adoptcli; removed T25 test-fold-viewcli
- 12-20 07:27 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-20 07:24 board-write by operator: changed T3 lym-long-lived-heap-cut: depends_on; changed T39 merge-in-landing-old-commit: depends_on; changed T41 gate-test-output-hint: depends_on; changed T7 loop-exited-names-finished-step: depends_on; changed T14 finalize-unrun-gate-escalation: depends_on; changed T18 cost-finding-baseline-provenance: depends_on; removed T2 land-notice-missing-on-landing; removed T20 cold-restore-bytes-in-lym
- 12-20 07:17 board-write by operator: changed T5 dobby-pass-wave-followup-a0c69b: depends_on; changed T3 lym-long-lived-heap-cut: depends_on; removed T12 test-cut-dobby-batten; removed T8 test-fold-machinecli
- 12-20 07:11 settle by ly:triage: the triage agent settled its line: tasks made: `loop-exited-names-finished-step` (`loop-exited-names-finished-step`), `finalize-unrun-gate-escalation` (`finalize-unrun-gate-escalation`), `cost-finding-baseline-provenance` (`cost-finding-baseline-provenance`), `remove-card-ranged-references` (`remove-card-ranged-references`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `loop-exited-names-finished-step`, `finalize-unrun-gate-escalation`, `cost-finding-baseline-provenance`, `remove-card-ranged-references`, because Each of the four notes became its own darn task and was released, since their work touches different packages (T14 is solid as it changes how a landing halts, the rest light). Waits are those the line names, plus test-fold-verifytree on T14 for a board notice; T7 also shares internal/shedverbs with test-cut-shed and dobby-pass-wave-followup-a0c69b, which the line named no wait for and which I did not add.
- 12-20 07:09 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-20 07:09 settle by ly:AUTONOMY: started the triage agent ly:triage over loop-exited-names-finished-step, finalize-unrun-gate-escalation, cost-finding-baseline-provenance, remove-card-ranged-references, because the note-to-task row gives the module the line's notes
- 12-20 07:08 settle by ly:AUTONOMY: mailed ly:orch the intake item with its orch instruction, because the orch verdict of the item's row
- 12-20 07:07 settle by ly:AUTONOMY: started the intake agent ly:intake over #522, #521, #520, #519, #518, because the intake row gives the module the timed intake
- 12-20 07:06 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-20 07:06 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-20 07:04 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-19 21:30 settle by ly:triage: the triage agent settled its line: tasks made: `landing-batch-keeps-place` (`landing-batch-keeps-place`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `landing-batch-keeps-place`, because Made the lone bug note landing-batch-keeps-place a darn task of profile solid and released it, waiting on the note's entries and on merge-in-landing-old-commit, which the board's chain notice named for internal/landingshed.
- 12-19 21:28 settle by ly:AUTONOMY: started the triage agent ly:triage over landing-batch-keeps-place, because the note-to-task row gives the module the line's notes
- 12-19 21:10 settle by ly:triage: the triage agent settled its line: tasks made: `beam-orch-strand-unlisted-name` (`beam-orch-strand-unlisted-name`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `beam-orch-strand-unlisted-name`, because Made the bug note beam-orch-strand-unlisted-name a darn task of profile light, set it to wait on test-cut-cli-misc, which also changes internal/orchcli, and released it.
- 12-19 21:08 settle by ly:AUTONOMY: started the triage agent ly:triage over beam-orch-strand-unlisted-name, because the note-to-task row gives the module the line's notes
- 12-19 20:59 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-19 20:53 settle by ly:triage: the triage agent settled its line: tasks made: `merge-in-landing-old-commit` (`merge-in-landing-old-commit`), `gate-test-output-hint` (`gate-test-output-hint`), `preflight-untracked-dot-lym` (`preflight-untracked-dot-lym`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `merge-in-landing-old-commit`, `gate-test-output-hint`, `preflight-untracked-dot-lym`, because The three notes touch different packages, so each became its own darn task (B1 solid for data risk, B2 and E3 light), got the waits the line names, and was released.
- 12-19 20:52 board-write by operator: changed F1 dobby-pass-wave-c21aa2-decisions: depends_on; removed T18 dobby-pass-wave-followup-004f87
- 12-19 20:51 settle by ly:AUTONOMY: started the triage agent ly:triage over merge-in-landing-old-commit, gate-test-output-hint, preflight-untracked-dot-lym, because the note-to-task row gives the module the line's notes
- 12-19 20:51 settle by ly:AUTONOMY: mailed ly:orch the intake item with its orch instruction, because the orch verdict of the item's row
- 12-19 20:50 settle by ly:AUTONOMY: started the intake agent ly:intake over #517, #516, #515, because the intake row gives the module the timed intake
- 12-19 20:47 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `septim-wsl-memory-48gb`; notes waiting: none; notes gone: none; tasks released: none, because Set a triage_skip on the one listed note: it is type user, which the rule set never makes a task, and it is a step on another machine (Septim).
- 12-19 20:46 settle by ly:AUTONOMY: started the triage agent ly:triage over septim-wsl-memory-48gb, because the note-to-task row gives the module the line's notes
- 12-19 20:38 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-19 20:23 board-write by operator: changed T1 farm-refuses-during-deploy-gap: depends_on; changed F1 wait-process-li-6068b4-decisions: depends_on; removed T8 wait-process-live-after-figures; removed U1 step-test-cut-gate-repo-f9c01ed5
- 12-19 20:17 settle by ly:triage: the triage agent settled its line: tasks made: `farm-refuses-during-deploy-gap` (`farm-refuses-during-deploy-gap`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `farm-refuses-during-deploy-gap`, because Made the lone bug note B1 a darn task with profile solid, since it changes how farm-hosted gate calls are placed, and released it with the three waits the line named; wait-process-live-after-figures records no touches, so the orch may fill them.
- 12-19 20:16 settle by ly:AUTONOMY: started the triage agent ly:triage over farm-refuses-during-deploy-gap, because the note-to-task row gives the module the line's notes
- 12-19 20:14 board-write by operator: changed T8 wait-process-live-after-figures: depends_on; removed T7 lym-wait-process-fold
- 12-19 20:05 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `step-test-cut-gate-repo-f9c01ed5`; notes waiting: none; notes gone: none; tasks released: none, because The one listed note has type user, which the board entry-types rules never make a task, and its step waits on the operator and the machine septim, so I set a triage_skip on it and made no task.
- 12-19 20:05 settle by ly:AUTONOMY: started the triage agent ly:triage over step-test-cut-gate-repo-f9c01ed5, because the note-to-task row gives the module the line's notes
- 12-19 19:56 board-write by operator: changed F1 test-cut-rank-by-cost-decisions: depends_on; removed T13 test-cut-rank-by-cost
- 12-19 19:49 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-19 19:48 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-19 19:45 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-19 19:43 settle by ly:triage: the triage agent settled its line: tasks made: `stale-five-hour-window-shown` (`stale-five-hour-window-shown`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `stale-five-hour-window-shown`, because Made the bug note B1 a darn task of profile light (now T3), with touches internal/shuttleengine/claudeengine, and released it with no depends_on, as it names no wait and no open task overlaps it.
- 12-19 19:43 board-write by operator: changed T6 stale-branch-baseline-halt: depends_on; removed T3 release-gate-farm-deadlock
- 12-19 19:43 settle by ly:AUTONOMY: started the triage agent ly:triage over stale-five-hour-window-shown, because the note-to-task row gives the module the line's notes
- 12-19 19:24 settle by ly:AUTONOMY: mailed ly:orch the triage item with its orch instruction, because the orch verdict of the item's row
- 12-19 19:23 settle by ly:AUTONOMY: started the triage agent ly:triage over wait-process-live-after-figures, because the note-to-task row gives the module the line's notes
- 12-19 19:04 board-write by operator: changed T2 land-notice-missing-on-landing: depends_on; changed T6 stale-branch-baseline-halt: depends_on; changed T7 lym-wait-process-fold: depends_on; removed T8 lym-idle-process-memory
- 12-19 18:51 settle by ly:AUTONOMY: mailed ly:orch the triage item with its orch instruction, because the orch verdict of the item's row
- 12-19 18:50 settle by ly:AUTONOMY: started the triage agent ly:triage over stale-branch-baseline-halt, farm-update-copy-back, because the note-to-task row gives the module the line's notes
- 12-19 18:50 settle by ly:AUTONOMY: mailed ly:orch the intake item with its orch instruction, because the orch verdict of the item's row
- 12-19 18:49 settle by ly:AUTONOMY: started the intake agent ly:intake over #514, #513, because the intake row gives the module the timed intake
- 12-19 18:47 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-19 18:33 settle by ly:triage: the triage agent settled its line: tasks made: `land-notice-missing-on-landing` (`land-notice-missing-on-landing`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `land-notice-missing-on-landing`, because Made the lone bug note a darn task with profile light and released it, waiting on dobby-pass-wave-followup-a0c69b and lym-idle-process-memory.
- 12-19 18:32 settle by ly:AUTONOMY: started the triage agent ly:triage over land-notice-missing-on-landing, because the note-to-task row gives the module the line's notes
- 12-19 18:08 board-write by operator: changed T7 testtiming-redundancy-capped: depends_on; removed T6 testtiming-redundancy-memory
- 12-19 18:07 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-19 17:47 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-19 17:45 board-write by operator: changed T5 dobby-pass-wave-followup-a0c69b: depends_on; changed T16 test-cut-landing-fabric: depends_on; changed T3 deploy-race-two-landings: depends_on; removed T18 dobby-pass-pause-followup-ed4690
- 12-19 17:20 settle by ly:triage: the triage agent settled its line: tasks made: `driftcli-repeats-engine-cases` (`driftcli-repeats-engine-cases`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: none, because Made E4 (now T4) a draft darn task, profile light, touches internal/driftcli, left unreleased because it stays in project test-cut. For its release: it should wait on test-cut-cli-misc, which filed the note and whose touches include internal/driftengine, the engine tests this cut relies on; the two share no path, so no overlap notice will ask for that wait. The task keeps the note's brief, since a triage create write may not change it.
- 12-19 17:19 settle by ly:AUTONOMY: started the triage agent ly:triage over driftcli-repeats-engine-cases, because the note-to-task row gives the module the line's notes
- 12-19 17:05 board-write by operator: changed T18 dobby-pass-pause-followup-ed4690: depends_on; changed T16 test-cut-landing-fabric: depends_on; changed T21 farm-gate-drops-update-files: depends_on; changed T2 fixture-pair-add-followup-603b7a: depends_on; removed T8 fixture-pair-add-cheap; removed T4 farm-keep-runs-on-septim; removed U2 step-cold-restore-sent-32a623a0
- 12-19 17:04 settle by ly:triage: the triage agent settled its line: tasks made: `deploy-race-two-landings` (`deploy-race-two-landings`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `deploy-race-two-landings`, because The one listed note is a bug, so it became a darn task of profile solid (it changes release signing), touching tools/deploy, and was released with its wait on dobby-pass-pause-followup-ed4690.
- 12-19 17:03 settle by ly:AUTONOMY: started the triage agent ly:triage over deploy-race-two-landings, because the note-to-task row gives the module the line's notes
- 12-19 17:00 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-19 17:00 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-19 16:49 settle by ly:AUTONOMY: mailed ly:orch the triage item with its orch instruction, because the orch verdict of the item's row
- 12-19 16:49 settle by ly:AUTONOMY: started the triage agent ly:triage over fixture-pair-add-followup-603b7a, because the note-to-task row gives the module the line's notes
- 12-19 16:47 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-19 16:37 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `cold-restore-measure-setup`; notes waiting: none; notes gone: none; tasks released: none, because Set triage_skip on the one listed note, because a user note is never a task and its steps need the operator to approve each measuring policy.
- 12-19 16:36 settle by ly:AUTONOMY: started the triage agent ly:triage over cold-restore-measure-setup, because the note-to-task row gives the module the line's notes
- 12-19 16:27 board-write by operator: changed T13 cold-restore-sent-bytes: depends_on; changed T5 dobby-pass-wave-followup-a0c69b: depends_on; changed T21 farm-gate-drops-update-files: depends_on; removed T6 tent-policy-agent-cache
- 12-19 16:24 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `step-cold-restore-sent-32a623a0`; notes waiting: none; notes gone: none; tasks released: none, because The one listed note is of type user, which `lym board entry-types` makes never a task, so I set a triage_skip on it, since only the operator can take its step (`lym tenter approve`).
- 12-19 16:24 settle by ly:RELAY: dropped ly:cold-restore-sent-bytes:darn's reply #10164, because its forward has no entry in the relay record
- 12-19 16:23 settle by ly:AUTONOMY: started the triage agent ly:triage over step-cold-restore-sent-32a623a0, because the note-to-task row gives the module the line's notes
- 12-19 15:54 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `test-cut-second-wave`; notes waiting: none; notes gone: none; tasks released: none, because test-cut-second-wave is a user note, which is never a task; it is a decision to take after test-cut-shuttle lands, so I set triage_skip on it and made nothing.
- 12-19 15:54 settle by ly:AUTONOMY: started the triage agent ly:triage over test-cut-second-wave, because the note-to-task row gives the module the line's notes
- 12-19 15:51 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-19 15:50 board-write by operator: changed T8 fixture-pair-add-cheap: depends_on; changed T21 farm-gate-drops-update-files: depends_on; removed T2 finalize-read-sharing
- 12-19 15:48 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-19 15:47 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-19 15:42 settle by ly:RELAY: dropped ly:orch's reply #10130, because its forward has no entry in the relay record
- 12-19 15:41 board-write by operator: changed T10 test-cut-gate-report: depends_on; changed T4 farm-keep-runs-on-septim: depends_on; changed T21 farm-gate-drops-update-files: depends_on; removed T20 test-growth-guard
- 12-19 15:39 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-19 15:32 settle by ly:RELAY: dropped ly:orch's reply #10112, because its forward has no entry in the relay record
- 12-19 15:32 settle by ly:RELAY: dropped ly:test-cut-shed:plan's reply #10110, because its forward has no entry in the relay record
- 12-19 15:26 board-write by operator: changed T21 farm-gate-drops-update-files: depends_on; removed T7 peer-slots-verb
- 12-19 15:18 settle by ly:RELAY: dropped ly:orch's reply #10097, because its forward has no entry in the relay record
- 12-19 15:11 board-write by operator: changed T18 dobby-pass-pause-followup-ed4690: depends_on; changed T2 finalize-read-sharing: depends_on; changed T8 fixture-pair-add-cheap: depends_on; changed T21 farm-gate-drops-update-files: depends_on; removed T3 git-reads-in-process
- 12-19 15:09 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-19 15:03 settle by ly:triage: the triage agent settled its line: tasks made: `git-reads-in-pro-followup-da5076` (`git-reads-in-pro-followup-da5076`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: none, because Made the lone enhancement note E4 into the draft darn task T22, profile solid as a wide change to the test rig. It stays a draft with no depends_on set, since it sits in project gate-speed and the draft offer releases it with its project; the line's waits for that release are git-reads-in-process, finalize-read-sharing and fixture-pair-add-cheap.
- 12-19 15:03 settle by ly:AUTONOMY: started the triage agent ly:triage over git-reads-in-pro-followup-da5076, because the note-to-task row gives the module the line's notes
- 12-19 14:50 settle by ly:triage: the triage agent settled its line: tasks made: `farm-gate-drops-update-files` (`farm-gate-drops-update-files`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `farm-gate-drops-update-files`, because Made the lone bug note a darn task with profile light (T21) and released it, waiting on the entries the line names and on test-cut-gate-report, which a set-deps notice asked to chain.
- 12-19 14:49 settle by ly:AUTONOMY: started the triage agent ly:triage over farm-gate-drops-update-files, because the note-to-task row gives the module the line's notes
- 12-19 14:49 settle by ly:AUTONOMY: mailed ly:orch the intake item with its orch instruction, because the orch verdict of the item's row
- 12-19 14:48 settle by ly:AUTONOMY: started the intake agent ly:intake over #512, because the intake row gives the module the timed intake
- 12-19 14:48 settle by ly:RELAY: dropped ly:orch's reply #10072, because its forward has no entry in the relay record
- 12-19 14:47 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-19 14:35 board-write by operator: changed T10 test-cut-gate-report: depends_on; changed T20 test-growth-guard: depends_on; removed T7 baseline-stale-branch
- 12-19 14:32 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-19 14:31 board-write by operator: changed T18 dobby-pass-pause-followup-ed4690: depends_on; changed T17 test-cut-loom-plan: depends_on; changed T19 test-cut-cli-misc: depends_on; removed T4 loomcli-pair-beam-git-cut
- 12-19 14:02 board-write by operator: changed T18 dobby-pass-pause-followup-ed4690: depends_on; removed T2 dobby-pass-gate-remaining-calls
- 12-19 13:56 board-write by operator: changed T6 tent-policy-agent-cache: depends_on; removed T10 farmlive-release-only
- 12-19 13:54 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-19 13:47 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-19 13:32 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-19 13:18 settle by ly:triage: the triage agent settled its line: tasks made: `answerer-verdict-seq-field` (`answerer-verdict-seq-field`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `answerer-verdict-seq-field`, because Made the lone bug note a darn task of profile light (handle T1), set its depends_on to the three waits the triage line names, and released it.
- 12-19 13:17 settle by ly:AUTONOMY: started the triage agent ly:triage over answerer-verdict-seq-field, because the note-to-task row gives the module the line's notes
- 12-19 13:06 board-write by operator: changed T2 dobby-pass-gate-remaining-calls: depends_on; changed T18 dobby-pass-pause-followup-ed4690: depends_on; removed T1 dobby-pass-wave-followup-0ae4d0
- 12-19 13:02 settle by ly:triage: the triage agent settled its line: tasks made: `dobby-pass-wave-followup-a0c69b` (`dobby-pass-wave-followup-a0c69b`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: none, because Made E4 the draft darn task T5 (profile solid) by itself, and left it unreleased with no depends_on, because it stays in project gate-speed and the draft offer releases it with that project; at release it needs depends_on dobby-pass-wave-followup-0ae4d0 (which adds the code it builds on), dobby-pass-gate-remaining-calls and dobby-pass-pause-followup-ed4690.
- 12-19 13:01 settle by ly:AUTONOMY: started the triage agent ly:triage over dobby-pass-wave-followup-a0c69b, because the note-to-task row gives the module the line's notes
- 12-19 12:57 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-19 12:56 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-19 12:56 board-write by operator: changed T10 farmlive-release-only: depends_on; changed T3 boardengine-git-calls-rest: depends_on; removed T9 gatecli-test-cost-cut; removed T16 boardengine-broad-flow-tests
- 12-19 12:46 settle by ly:triage: the triage agent settled its line: tasks made: `reedcli-ctrlc-smoke-flaky` (`reedcli-ctrlc-smoke-flaky`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: none, because Made reedcli-ctrlc-smoke-flaky (T4) a draft darn task, profile light, as a lone bug note, and added label reed. Left it a draft with no depends_on, since gate-speed is neither done, a beam nor a bundled-fixes project; the line's waits for it are gatecli-test-cost-cut, battencli-broad-flow-tests and boardengine-broad-flow-tests.
- 12-19 12:46 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-19 12:46 settle by ly:AUTONOMY: started the triage agent ly:triage over reedcli-ctrlc-smoke-flaky, because the note-to-task row gives the module the line's notes
- 12-19 12:46 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-19 12:41 board-write by operator: removed T4 loomcli-broad-flow-tests; removed T17 fabriccli-broad-flow-tests
- 12-19 12:33 settle by ly:triage: the triage agent settled its line: tasks made: `boardengine-git-calls-rest` (`boardengine-git-calls-rest`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: none, because Made boardengine-git-calls-rest a draft darn task (profile solid, project gate-speed, touches internal/hubforge and internal/boardengine) and left it a draft with no depends_on, because triage-rules leaves a task in gate-speed for the draft offer; at release it should wait on gatecli-test-cost-cut, loomcli-broad-flow-tests, battencli-broad-flow-tests, boardengine-broad-flow-tests (halted at Code-Bouncer) and fabriccli-broad-flow-tests. The upsert's hub-config warning on the body looks like a false match on "config and remote reads".
- 12-19 12:32 settle by ly:AUTONOMY: started the triage agent ly:triage over boardengine-git-calls-rest, because the note-to-task row gives the module the line's notes
- 12-19 12:30 board-write by operator: changed T1 dobby-pass-wave-followup-0ae4d0: depends_on; changed T2 dobby-pass-gate-remaining-calls: depends_on; changed T18 dobby-pass-pause-followup-ed4690: depends_on; removed T14 dobby-pass-panic-containment
- 12-19 12:30 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-19 12:23 board-write by operator: changed T9 gatecli-test-cost-cut: depends_on; removed T3 gate-report-slowest-tests
- 12-19 12:22 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-19 12:18 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-19 12:14 board-write by operator: removed T15 anchor-root-fallback; removed T19 dobby-reexec-hol-followup-ef7bb3
- 12-19 11:46 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-19 11:34 board-write by operator: changed T6 tent-policy-agent-cache: depends_on; removed T5 tent-session-bytes-overrun; removed T7 peer-approve-hubs-slots
- 12-19 11:30 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-19 11:27 board-write by operator: changed T19 dobby-reexec-hol-followup-ef7bb3: depends_on; removed T12 dobby-reexec-hold-bound
- 12-19 11:13 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `dobby-reexec-hol-followup-ef7bb3`; notes waiting: none; notes gone: none; tasks released: none, because Set triage_skip on E4 as not for now and made no task: it measures a day of hold log lines that dobby-reexec-hold-bound has not landed yet, so a darn run started on landing would find no data. Clear the skip once a day of those lines exists.
- 12-19 11:12 settle by ly:AUTONOMY: started the triage agent ly:triage over dobby-reexec-hol-followup-ef7bb3, because the note-to-task row gives the module the line's notes
- 12-19 11:08 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-19 11:04 settle by ly:AUTONOMY: mailed ly:orch the triage item with its orch instruction, because the orch verdict of the item's row
- 12-19 11:04 settle by ly:AUTONOMY: started the triage agent ly:triage over tenter-start-label-attribution, because the note-to-task row gives the module the line's notes
- 12-19 10:48 board-write by operator: changed T11 farm-probe-wsl-o-followup-c9700c: depends_on; changed T7 peer-approve-hubs-slots: depends_on; removed T17 farm-probe-wsl-only-on-wsl
- 12-19 10:46 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-19 10:42 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-19 10:41 board-write by operator: changed T14 dobby-pass-panic-containment: depends_on; changed T2 dobby-pass-gate-remaining-calls: depends_on; changed T18 dobby-pass-pause-followup-ed4690: depends_on; removed T12 peer-machines-live-trial; removed T13 dobby-pass-pause-gate
- 12-19 10:37 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `farm-probe-wsl-o-followup-c9700c`; notes waiting: none; notes gone: none; tasks released: none, because Set triage_skip on the one listed note: its recording needs the operator to run a command on Septim, which no run agent can do, so it waits on work outside this machine's agents.
- 12-19 10:36 settle by ly:AUTONOMY: started the triage agent ly:triage over farm-probe-wsl-o-followup-c9700c, because the note-to-task row gives the module the line's notes
- 12-19 10:33 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-19 10:31 board-write by operator: removed T11 run-scripts-in-repo-language; removed U2 step-peer-machines-live-e65dc38c; removed U3 step-peer-machines-live-77bf6d4b; removed U4 step-peer-machines-live-862009c9
- 12-19 10:18 board-write by operator: changed T10 farmlive-release-only: depends_on; removed T16 farmlive-test-sleep
- 12-19 10:17 board-write by operator: removed T4 trial-step3-rer-c9a015-decisions; removed U1 step-trial-step3-rer-c9-531fcad3
- 12-19 10:16 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `step-peer-machines-live-862009c9`; notes waiting: none; notes gone: none; tasks released: none, because The one listed note is a user note, which the entry types rule never makes a task, so I set triage_skip on it and made no task.
- 12-19 10:16 settle by ly:AUTONOMY: started the triage agent ly:triage over step-peer-machines-live-862009c9, because the note-to-task row gives the module the line's notes
- 12-19 10:15 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `step-peer-machines-live-77bf6d4b`; notes waiting: none; notes gone: none; tasks released: none, because The one listed note is of type user, which is never a task and needs a peer approval only the operator can give, so I set a triage_skip on it and changed nothing else.
- 12-19 10:15 settle by ly:AUTONOMY: started the triage agent ly:triage over step-peer-machines-live-77bf6d4b, because the note-to-task row gives the module the line's notes
- 12-19 10:12 settle by ly:triage: the triage agent settled its line: tasks made: `dobby-pass-pause-followup-ed4690` (`dobby-pass-pause-followup-ed4690`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `dobby-pass-pause-followup-ed4690`, because Made the lone enhancement note a darn task of profile solid and released it, waiting on the four dobby-pass tasks the line names.
- 12-19 10:12 settle by ly:AUTONOMY: started the triage agent ly:triage over dobby-pass-pause-followup-ed4690, because the note-to-task row gives the module the line's notes
- 12-19 09:52 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `step-peer-machines-live-e65dc38c`; notes waiting: none; notes gone: none; tasks released: none, because The one listed note is a user note, which is never a task, and records a step only the operator can take (`lym peer start`), so I set a triage_skip on it and made no task.
- 12-19 09:51 settle by ly:AUTONOMY: started the triage agent ly:triage over step-peer-machines-live-e65dc38c, because the note-to-task row gives the module the line's notes
- 12-19 09:48 settle by ly:triage: the triage agent settled its line: tasks made: `anchor-root-fallback` (`anchor-root-fallback`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `anchor-root-fallback`, because Made bug note anchor-root-fallback a darn task of profile solid, set its wait on tent-policy-agent-cache and released it.
- 12-19 09:47 settle by ly:AUTONOMY: started the triage agent ly:triage over anchor-root-fallback, because the note-to-task row gives the module the line's notes
- 12-19 09:47 settle by ly:AUTONOMY: mailed ly:orch the intake item with its orch instruction, because the orch verdict of the item's row
- 12-19 09:47 settle by ly:AUTONOMY: started the intake agent ly:intake over #511, because the intake row gives the module the timed intake
- 12-19 09:46 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-19 09:45 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `approve-local-tcp-sandboxes`; notes waiting: none; notes gone: none; tasks released: none, because The one listed note, approve-local-tcp-sandboxes (U2), has type user, which is never a task, so I set a triage_skip on it; the lym tenter approve runs it records are the operator's to take.
- 12-19 09:45 settle by ly:AUTONOMY: started the triage agent ly:triage over approve-local-tcp-sandboxes, because the note-to-task row gives the module the line's notes
- 12-19 09:44 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `step-trial-step3-rer-c9-531fcad3`; notes waiting: none; notes gone: none; tasks released: none, because The one listed note is a `user` note, which the entry types never make a task and which records a step only the operator can take, so I set a triage_skip on it and made no task.
- 12-19 09:44 settle by ly:AUTONOMY: started the triage agent ly:triage over step-trial-step3-rer-c9-531fcad3, because the note-to-task row gives the module the line's notes
- 12-19 09:43 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-19 09:43 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-19 09:40 settle by ly:triage: the triage agent settled its line: tasks made: `dobby-pass-gate-remaining-calls` (`dobby-pass-gate-remaining-calls`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `dobby-pass-gate-remaining-calls`, because Made the one listed bug note a darn task with profile solid, since its change spans several packages, and released it waiting on dobby-pass-pause-gate (the note's own wait), dobby-pass-panic-containment and dobby-pass-wave-followup-0ae4d0 (chained on internal/battencli, as the board notices asked).
- 12-19 09:40 settle by ly:AUTONOMY: mailed ly:orch the triage item with its orch instruction, because the orch verdict of the item's row
- 12-19 09:39 settle by ly:AUTONOMY: started the triage agent ly:triage over dobby-pass-gate-remaining-calls, because the note-to-task row gives the module the line's notes
- 12-19 09:39 board-write by operator: changed T6 tent-policy-agent-cache: depends_on; changed T5 tent-session-bytes-overrun: depends_on; changed R1 trial-step3-rer-c9a015-decisions: depends_on; changed T8 tenter-bytes-notice-names-no-run: depends_on; changed F2 bench-tier-time-b4678b-decisions: depends_on; removed T4 tent-local-tcp-blocks-vstest; removed T2 cost-baseline-gate-noise-floor; removed T12 bench-tier-times-neve-septim
- 12-19 09:38 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-19 09:28 board-write by operator: changed T8 tenter-bytes-notice-names-no-run: depends_on; removed T3 creel-machine-mail-link-gate; removed T7 red-first-prose-only-pass

