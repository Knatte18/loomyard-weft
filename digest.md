# Hub digest

The important events of the 24 hours up to 2026-12-26T18:19:04Z UTC, newest first, grouped by entry.
It is rendered from `_lym/events/hub-events.jsonl` on every change of the record and is overwritten.

## dev-build-spares-other-hubs

- 12-26 18:19 settle by ly:orch: decision add: The hardener's own throwaway hubs are a dev build's sandboxes, because lym harden sandbox new makes those hubs to run on the worktree's own .dev-bin lym, and they stand in no list, so the listed-hubs rule alone would stop the hardener.
- 12-26 18:18 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-26 18:15 run-start by ly:DOBBY: started the run's first pass
- 12-26 17:56 board-write by ly:orch: changed T7 dev-build-spares-other-hubs: released, because Operator 2026-12-26: it must be fixed
- 12-26 17:56 board-write by ly:orch: changed T7 dev-build-spares-other-hubs: released, status draft → none, because Operator 2026-12-26: it must be fixed
- 12-26 17:56 board-write by ly:orch: created T7 dev-build-spares-other-hubs (task), because Operator 2026-12-26: a trial build must not rewrite such settings, it must be fixed

## T6 trust-screen-enter-unchecked

- 12-26 18:15 board-write by ly:triage: changed T6 trust-screen-enter-unchecked: released, status draft → none, because triage release of the darn task made from note trust-screen-enter-unchecked: no feature label and no operator hold
- 12-26 18:15 board-write by ly:triage: changed T6 trust-screen-enter-unchecked: handle B1 → T6, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because triage of note trust-screen-enter-unchecked: a bug becomes a darn task, one ordinary change so profile light
- 12-26 18:14 board-write by ly:orch: created B1 trust-screen-enter-unchecked (note), because Found when the live test of ask-state-outlives-dialog died at the trust screen; the code sends Enter without reading the pane after the move

## ask-state-outlives-dialog

- 12-26 18:14 settle by ly:RELAY: relayed ly:orch's answer to question #12007 to ly:ask-state-outlives-dialog:code-burler-fix, because the orch answered the forward of the question
- 12-26 18:14 settle by ly:RELAY: handed question #12007 on to ly:orch, because the answerer escalated: The record reserves this decision for the parent. The ruling parent-ebdb39 in decision-record.md, on finding F1, grants one tier3 run of TestSmokeTurnsHookCapture and says "If the test itself fails, ask the parent before a second run." A second run would go beyond that leave, so the case "The answer would widen the run's scope" holds. The gate log 20261226T181214Z-tier3-2382271.log confirms that the test itself failed, in runner.Start at smoke_turns_test.go:672: Claude Code showed the "Trust this folder?" gate with the caret on "No, exit" and then said the folder is not trusted. The asker's explanation, a lost Down press, is its own unverified guess. The question for the orch is whether the run may run the same command once more. If not, the asker says it defers F1 and keeps the old recording.
- 12-26 18:14 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-26 18:14 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-26 18:14 settle by ly:RELAY: batched the held-turn notice #12008 of ly:ask-state-outlives-dialog:code-burler-fix, because an answerer works on its question #12007
- 12-26 18:13 settle by ly:RELAY: started an answerer for question #12007 from ly:ask-state-outlives-dialog:code-burler-fix, because an answerer reads the run's records before its question reaches the orch
- 12-26 18:08 settle by ly:orch: resume, because The parent settled F1 and F4 of Code-Review round 1
- 12-26 18:08 settle by ly:orch: circling continue: Code-Bouncer round 1, because Both findings are ruled: one tier3 recording for F1, the gap accepted with a doc correction for F4
- 12-26 18:08 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-26 18:08 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-26 18:08 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-26 18:08 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-26 17:43 settle by ly:RELAY: relayed ly:orch's answer to question #11982 to ly:ask-state-outlives-dialog:darn, because the orch answered the forward of the question
- 12-26 17:43 settle by ly:RELAY: handed question #11982 on to ly:orch, because the answerer escalated: The run's records grant no leave for a tier3 run, and the case "the answer is not stated in the entry or record" applies, so it is not mine to grant. The board entry's body holds only Seen, Cause and Idea; the decision record has that text under Goal, with Scope, Decisions, Constraints and every other section empty, and no Added after Discussion entry. `lym config gate --resolved` shows no tiers.tier3.billed: false, so tier3 is billed, and pattern/PATTERN-test-stand-ins.md says "Running `tier3` is the operator's call, so a run asks its parent for it." The darn writer's instruction (contracts/stencils/darn/darn-fragment-make-change-gated.md) says the same, and that without leave the writer makes the change without the run. Asked: one run of `lym gate test --tier tier3 ./internal/shuttlecli -- -run '^TestSmokeTurnsHookCapture$'` (one real Haiku session), to confirm that PostToolBatch fires after a denied permission dialog, which the committed fix relies on and the hooks reference does not state. The orch or the operator decides whether to give leave.
- 12-26 17:43 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-26 17:43 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-26 17:43 settle by ly:RELAY: batched the held-turn notice #11983 of ly:ask-state-outlives-dialog:darn, because an answerer works on its question #11982
- 12-26 17:42 settle by ly:RELAY: started an answerer for question #11982 from ly:ask-state-outlives-dialog:darn, because an answerer reads the run's records before its question reaches the orch
- 12-26 17:31 run-start by ly:DOBBY: started the run's first pass
- 12-26 16:59 board-write by ly:orch: changed T13 ask-state-outlives-dialog: released, status draft → none, because Draft offer 41dfab4308ce: no operator hold in the body; it waits on the two running tasks whose paths it overlaps.
- 12-26 16:59 board-write by ly:orch: changed T13 ask-state-outlives-dialog: depends_on, because Draft offer 41dfab4308ce: no operator hold in the body; it waits on the two running tasks whose paths it overlaps.
- 12-26 16:48 board-write by ly:triage: changed T13 ask-state-outlives-dialog: handle B1 → T13, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because triage of note ask-state-outlives-dialog alone: a bug becomes a darn task; solid because a wrong release would read a waiting session as working
- 12-26 16:47 board-write by ly:orch: created B1 ask-state-outlives-dialog (note), because Confirmed fault from the Snake trial, question #11960; the trial files each fault as a note of this project.

## snake-goal-trial

- 12-26 18:03 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-26 18:03 settle by ly:orch: hold: The writer only waits for the Snake goal project in lyt; the orch waits in its place and lifts this hold when lyt:orch reports the project over, because The operator asked that no agent sits waiting on the trial; its state is committed as 3ab8f37f3
- 12-26 18:03 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-26 18:02 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-26 17:48 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-26 17:43 settle by ly:RELAY: mailed ly:orch the chase item with its orch instruction, because the orch verdict of the item's kind
- 12-26 17:33 settle by ly:RELAY: batched the held-turn notice #11977 of ly:snake-goal-trial:darn, because its last question was answered at 2026-12-26T16:47:54Z and it has posted nothing since
- 12-26 17:32 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 17:32 settle by ly:RELAY: settled question #11956 unanswered, because the orch left its forward unanswered
- 12-26 17:17 knock-off by ly:DOBBY: knock-off snake-goal-trial question-11956: the question #11956 from ly:snake-goal-trial:darn is unanswered for 30 minutes; nothing settled it since its chase fell due at 2026-12-26T16:56:52Z; way forward: reply here with how to settle it
- 12-26 16:48 settle by ly:RELAY: batched the held-turn notice #11964 of ly:snake-goal-trial:darn, because its last question was answered at 2026-12-26T16:47:54Z and it has posted nothing since
- 12-26 16:47 settle by ly:RELAY: relayed ly:orch's answer to question #11954 to ly:snake-goal-trial:darn, because the orch answered the forward of the question
- 12-26 16:47 settle by ly:RELAY: handed question #11956 on to ly:orch, because the answerer escalated: The message is a status report that ends by waiting for a reply when the goal is reached, a limit stops the project, or it stands still. The records give that reply to the orch: the decision record's "Who runs it" says "While the trial waits, for the operator or for the project, the writer asks the orch to say when to go on, and does not poll." It depends on the live state of the lyt project, which is outside this run's records (a view across runs), and an answer now would not reach the asker at that later time. So the orch needs to tell ly:snake-goal-trial:darn when to go on. The reported fault (a PermissionRequest ask signal that nothing releases when the call ends) is for information; the record says each fault goes on this hub's board as a note in the project goal-driven-projects, and darn says it is listed.
- 12-26 16:47 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-26 16:47 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-26 16:47 settle by ly:RELAY: batched the held-turn notice #11958 of ly:snake-goal-trial:darn, because an answerer works on its question #11956
- 12-26 16:46 settle by ly:RELAY: handed question #11954 on to ly:orch, because the answerer escalated: The message from darn reports a recorded stop in `lyt` (a dialog in snake-hidden-screen at 17:43:06, denied at 17:45:29 by Claude Code's check, no person acted, nothing repaired) and asks to be told when the goal is reached, a limit stops the project, or it stands still. That needs the live state of another hub's run and a reply at a later time, which this one-time answer cannot give. The board entry, under "Who runs it", says: "While the trial waits, for the operator or for the project, the writer asks the orch to say when to go on, and does not poll." So the orch owns the follow-up. Step 7 of "What to run" ("When it stands still, record the state before anyone repairs it.") agrees with darn repairing nothing.
- 12-26 16:46 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-26 16:46 settle by ly:RELAY: started an answerer for question #11956 from ly:snake-goal-trial:darn, because an answerer reads the run's records before its question reaches the orch
- 12-26 16:46 settle by ly:RELAY: started an answerer for question #11954 from ly:snake-goal-trial:darn, because an answerer reads the run's records before its question reaches the orch
- 12-26 16:45 settle by ly:RELAY: relayed ly:orch's answer to question #11930 to ly:snake-goal-trial:darn, because the orch answered the forward of the question
- 12-26 16:41 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-26 16:32 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-26 16:32 settle by ly:RELAY: handed question #11930 on to ly:orch, because the answerer escalated: ly:snake-goal-trial:darn is not asking anything the records answer: it is waiting to be told that the Snake goal is reached, a limit stops the project, or it stands still. The decision record says: 'While the trial waits, for the operator or for the project, the writer asks the orch to say when to go on, and does not poll.' Telling when that has happened needs the state of the snake project in the hub lyt, which is another run's state and a view across runs. The orch should reply to darn when one of the three happens.
- 12-26 16:32 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-26 16:31 settle by ly:RELAY: started an answerer for question #11930 from ly:snake-goal-trial:darn, because an answerer reads the run's records before its question reaches the orch
- 12-26 16:31 settle by ly:RELAY: relayed ly:orch's answer to question #11921 to ly:snake-goal-trial:darn, because the orch answered the forward of the question
- 12-26 16:30 settle by ly:RELAY: handed question #11921 on to ly:orch, because the answerer escalated: The records do not answer it, and it needs a view across runs and another hub's state. Two requests are for the orch. First, darn asks to be told when to go on (goal reached, a limit stops the project, or it stands still, and then before anyone repairs it); the decision record says "the writer asks the orch to say when to go on, and does not poll" (decision-record.md line 41) and "When it stands still, record the state before anyone repairs it" (line 32), so the orch has to watch lyt and tell darn. Second, darn asks who set lyt's tier0 gate command at 17:26:40, who added trusted_hubs to lyt's creel config at 17:11:08, and whether a person had to prompt either; neither the board entry nor the decision record states this, so it has to be traced in lyt's own state. Darn needs it for the report's list of every time a person had to step in (line 53), and the record counts setting up the project's gate by hand as such a step (lines 34-35).
- 12-26 16:30 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-26 16:30 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-26 16:30 settle by ly:RELAY: batched the held-turn notice #11922 of ly:snake-goal-trial:darn, because an answerer works on its question #11921
- 12-26 16:30 settle by ly:RELAY: started an answerer for question #11921 from ly:snake-goal-trial:darn, because an answerer reads the run's records before its question reaches the orch
- 12-26 16:28 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-26 16:27 settle by ly:RELAY: relayed ly:orch's answer to question #11896 to ly:snake-goal-trial:darn, because the orch answered the forward of the question
- 12-26 16:10 settle by ly:RELAY: handed question #11896 on to ly:orch, because the answerer escalated: The asker wants a reply only once the operator has approved the Snake goal in the interview pane, or once the interview stops. The run's records cannot say when that happens: it needs a view across runs (the interview runs in hub lyt) and it waits on an approval only the operator can give in that pane. Decision record line 41 puts this wait on the orch: "While the trial waits, for the operator or for the project, the writer asks the orch to say when to go on, and does not poll." Request #11871 was settled unanswered, so ly:orch needs to tell ly:snake-goal-trial:darn when to go on, which per lines 31 and 32 is after the operator has approved the goal (then `lym beam start-goal snake`), or if the interview stops.
- 12-26 16:10 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-26 16:10 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-26 16:10 settle by ly:RELAY: batched the held-turn notice #11898 of ly:snake-goal-trial:darn, because an answerer works on its question #11896
- 12-26 16:09 settle by ly:RELAY: started an answerer for question #11896 from ly:snake-goal-trial:darn, because an answerer reads the run's records before its question reaches the orch
- 12-26 16:08 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 16:08 settle by ly:RELAY: settled question #11871 unanswered, because the orch left its forward unanswered
- 12-26 15:58 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-26 15:54 knock-off by ly:DOBBY: knock-off snake-goal-trial question-11871: the question #11871 from ly:snake-goal-trial:darn is unanswered for 31 minutes; nothing settled it since its chase fell due at 2026-12-26T15:33:37Z; way forward: reply here with how to settle it
- 12-26 15:24 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-26 15:23 settle by ly:RELAY: handed question #11871 on to ly:orch, because the answerer escalated: The message waits for the operator to hold the goal interview and approve the goal in its pane, a step only the operator can take from their own terminal (board entry snake-goal-trial, 'What to run' item 5: 'The interview is held by the agent in `lyt`, with the operator in that agent's pane' and 'Never answer for the operator, and never type into that pane'). The records hold no approval, and whether it has happened is state of another hub, so the orch has to see it through and tell darn when to go on.
- 12-26 15:23 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-26 15:23 settle by ly:RELAY: filed the user note step-snake-goal-trial-q-f218c3f3 for snake-goal-trial, because a run agent asked for a step only the operator can take, and the board holds it until the run moves on
- 12-26 15:23 settle by ly:RELAY: started an answerer for question #11871 from ly:snake-goal-trial:darn, because an answerer reads the run's records before its question reaches the orch
- 12-26 15:22 settle by ly:RELAY: batched the held-turn notice #11867 of ly:snake-goal-trial:darn, because its last question was answered at 2026-12-26T15:22:22Z and it has posted nothing since
- 12-26 15:22 settle by ly:RELAY: relayed ly:orch's answer to question #11863 to ly:snake-goal-trial:darn, because the orch answered the forward of the question
- 12-26 15:21 settle by ly:RELAY: handed question #11863 on to ly:orch, because the answerer escalated: This is for the orch: it needs a step in another hub, which the answerer cannot take. The entry's "Who runs it" section says a lym verb refused to a run's session "is asked of the orch, which runs it from the prime of `lyt`". The two commands (from /home/knatte/Code/lym-test-LYMHUB/lym-test, with D=/home/knatte/Code/loomyard-LYMHUB/snake-goal-trial/.dev-bin/lym) match step 5 of "What to run": a `motif` task with `motif.discussion.interactive` and `motif.discussion.goal_interview` on, made and released. The asker reports the run_settings write refused with "no orch of the entry's beam", so this hub's orch may be refused too; the asker says lyt's own orch or the operator may then run them. The interview needs the operator in the pane (step 5), so the orch should confirm the operator is there before running the second command, then tell the asker when to go on. Once the pane waits for the operator, step 5 has the asker send the orch the attach command.
- 12-26 15:21 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-26 15:21 settle by ly:RELAY: started an answerer for question #11863 from ly:snake-goal-trial:darn, because an answerer reads the run's records before its question reaches the orch
- 12-26 15:16 run-start by ly:DOBBY: started the run's first pass
- 12-26 15:16 board-write by ly:orch: changed T1 snake-goal-trial: released, status draft → none, because Approved by the operator on 2026-12-26
- 12-26 15:16 board-write by ly:orch: created T1 snake-goal-trial (task), because The operator said yes on 2026-12-26 to run Snake in lyt with a dev build

## dev-build-leaves-launchers

- 12-26 17:52 run-start by ly:DOBBY: started the run's first pass
- 12-26 17:52 board-write by ly:orch: changed T5 dev-build-leaves-launchers: released, status draft → none, because A bug found by the orch with a plain fix; released under auto on
- 12-26 17:52 board-write by ly:orch: created T5 dev-build-leaves-launchers (task), because The Snake trial build rewrote the launchers and a click let it change the scribe hub, 2026-12-26

## second-language-setup

- 12-26 17:49 run-start by ly:DOBBY: started the run's first pass
- 12-26 14:39 board-write by ly:orch: changed T10 second-language-setup: body, because operator 2026-12-26: any language lym is ever extended with, not a fixed list
- 12-26 14:38 board-write by ly:orch: changed T10 second-language-setup: released, status draft → none, because operator 2026-12-26: go on with several languages in one hub, the rest left to the orch
- 12-26 14:38 board-write by ly:orch: changed T10 second-language-setup: body, because operator 2026-12-26: lym must handle any mix of languages, Go included
- 12-26 14:38 board-write by ly:orch: created T10 second-language-setup (task), because operator 2026-12-26: yes to the design and to skipping, and the rest left to the orch

## T4 usage-drop-within-window

- 12-26 17:44 board-write by ly:orch: changed T4 usage-drop-within-window: released, because Operator wants it done quickly, 2026-12-26
- 12-26 17:44 run-start by ly:DOBBY: started the run's first pass
- 12-26 17:44 board-write by ly:orch: changed T4 usage-drop-within-window: released, status draft → none, because Operator said yes to the task, 2026-12-26
- 12-26 17:44 board-write by ly:orch: created T4 usage-drop-within-window (task), because Operator asked for this fix and wants it done quickly, 2026-12-26

## risk-secret-content

- 12-26 17:36 run-start by ly:DOBBY: started the run's first pass
- 12-26 16:33 board-write by ly:triage: changed T11 risk-secret-content: released, status draft → none, because triage of E5, E6 and E7: a triage agent releases the tasks it made
- 12-26 16:32 board-write by ly:triage: changed T11 risk-secret-content: depends_on, because triage of E5, E6 and E7: chained over docs/security.md
- 12-26 16:32 board-write by ly:triage: changed T11 risk-secret-content: handle E7 → T11, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because triage of E7: an enhancement note becomes a darn task, solid for its security data risk
- 12-26 16:31 board-write by ly:orch: created E7 risk-secret-content (note), because The operator answered U5 on 2026-12-26: accept eleven risks, refuse 1, 2, 3 and 8.

## gate-scope-per-language

- 12-26 17:29 settle by ly:RELAY: dropped the run-watch item of gate-scope-per-language, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-26 17:29 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-26 17:29 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-26 17:29 settle by arbiter: circling continue: Code-Bouncer round 1, because F5: the entry lets a source file of another hub language be skipped only before landing, and says landing still runs every tier whole, so landing keeps its behaviour from before this change: take the finding's second choice
- 12-26 16:18 run-start by ly:DOBBY: started the run's first pass
- 12-26 14:39 board-write by ly:orch: changed T6 gate-scope-per-language: body, because operator 2026-12-26: any language lym is ever extended with, not a fixed list
- 12-26 14:38 board-write by ly:orch: changed T6 gate-scope-per-language: released, status draft → none, because operator 2026-12-26: go on with several languages in one hub, the rest left to the orch
- 12-26 14:38 board-write by ly:orch: changed T6 gate-scope-per-language: body, because operator 2026-12-26: lym must handle any mix of languages, Go included
- 12-26 14:38 board-write by ly:orch: created T6 gate-scope-per-language (task), because operator 2026-12-26: yes to the design and to skipping, and the rest left to the orch

## hub-languages-around-gate

- 12-26 17:25 settle by ly:RELAY: dropped the run-watch item of hub-languages-around-gate, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-26 17:25 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-26 17:25 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-26 17:25 settle by arbiter: circling accept: Code-Bouncer round 1, because F5 ruled: the guard's current rule stands. A row that lists no source extension stands for a language the table does not know, so the guard cannot tell its interpreters from foreign ones and refuses none, whichever row gate.scoper names. No fixer work is left, F1 is closed and the live gate is not red.
- 12-26 16:18 run-start by ly:DOBBY: started the run's first pass
- 12-26 14:39 board-write by ly:orch: changed T7 hub-languages-around-gate: body, because operator 2026-12-26: any language lym is ever extended with, not a fixed list
- 12-26 14:38 board-write by ly:orch: changed T7 hub-languages-around-gate: released, status draft → none, because operator 2026-12-26: go on with several languages in one hub, the rest left to the orch
- 12-26 14:38 board-write by ly:orch: changed T7 hub-languages-around-gate: body, because operator 2026-12-26: lym must handle any mix of languages, Go included
- 12-26 14:38 board-write by ly:orch: created T7 hub-languages-around-gate (task), because operator 2026-12-26: yes to the design and to skipping, and the rest left to the orch

## P4 hub-several-languages

- 12-26 17:13 board-write by ly:orch: changed P4 hub-several-languages: body, because Board tidy 20261226T171122Z: farm-run-tier-language names a real farm run as its hand check and no entry carried it.
- 12-26 14:39 board-write by ly:orch: changed P4 hub-several-languages: body, because operator 2026-12-26: any language lym is ever extended with, not a fixed list
- 12-26 14:38 board-write by ly:orch: changed P4 hub-several-languages: body, because operator 2026-12-26: lym must handle any mix of languages, Go included
- 12-26 14:38 board-write by ly:orch: changed P4 hub-several-languages: body, handle F4 → P4, kind note → project, parked, touches, because operator 2026-12-26: yes to the design and to skipping, and the rest left to the orch
- 12-25 20:08 board-write by ly:orch: changed F4 hub-several-languages: depends_on, because The study comes first
- 12-25 20:08 board-write by ly:orch: changed F4 hub-several-languages: parked, because Parked on the operator's order
- 12-25 20:07 board-write by ly:orch: created F4 hub-several-languages (note), because The operator said yes in chat on 2026-12-25 to a note of its own that sandbox-repos-merge waits on

## goal-driven-projects

- 12-26 17:11 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-26 16:59 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-26 16:20 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-26 15:16 board-write by ly:orch: changed P2 goal-driven-projects: body, because Snake now runs on a dev build, on the word of the operator
- 12-26 13:25 board-write by ly:orch: changed P2 goal-driven-projects: body, because The operator chose Snake as the first real use, to start only once the parts are in place
- 12-26 12:46 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-26 11:44 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-26 09:14 board-write by ly:orch: changed P2 goal-driven-projects: body, because The design settled with the operator on 2026-12-26 is gathered here, in place of the notes project-goal and goal-driven-research-decisions
- 12-25 19:28 board-write by ly:orch: changed P2 goal-driven-projects: body, because The study has landed; board tidy 20261225T192651Z
- 12-25 18:52 settle by ly:AUTONOMY: offered the draft offer of goal-driven-projects in one batched draft-offer item, because its entries stood unchanged for the quiet window
- 12-25 18:40 board-write by ly:orch: created P2 goal-driven-projects (project), because the operator ordered a project for goal-driven work on 2026-12-25

## risk-edit-after-vetting

- 12-26 17:04 run-start by ly:DOBBY: started the run's first pass
- 12-26 16:32 board-write by ly:triage: changed T8 risk-edit-after-vetting: released, status draft → none, because triage of E5, E6 and E7: a triage agent releases the tasks it made
- 12-26 16:32 board-write by ly:triage: changed T8 risk-edit-after-vetting: depends_on, because triage of E5, E6 and E7: chained over docs/security.md
- 12-26 16:32 board-write by ly:triage: changed T8 risk-edit-after-vetting: handle E6 → T8, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because triage of E6: an enhancement note becomes a darn task, solid for its security data risk
- 12-26 16:31 board-write by ly:orch: created E6 risk-edit-after-vetting (note), because The operator answered U5 on 2026-12-26: accept eleven risks, refuse 1, 2, 3 and 8.

## risk-unmarked-outside-text

- 12-26 16:35 run-start by ly:DOBBY: started the run's first pass
- 12-26 16:32 board-write by ly:triage: changed T5 risk-unmarked-outside-text: released, status draft → none, because triage of E5, E6 and E7: a triage agent releases the tasks it made
- 12-26 16:32 board-write by ly:triage: changed T5 risk-unmarked-outside-text: handle E5 → T5, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because triage of E5: an enhancement note becomes a darn task, solid for its security data risk
- 12-26 16:31 board-write by ly:orch: created E5 risk-unmarked-outside-text (note), because The operator answered U5 on 2026-12-26: accept eleven risks, refuse 1, 2, 3 and 8.

## T12 risk-peer-key-files

- 12-26 16:33 board-write by ly:triage: changed T12 risk-peer-key-files: released, status draft → none, because triage of note risk-peer-key-files: enhancement darn task with no operator hold
- 12-26 16:33 board-write by ly:triage: changed T12 risk-peer-key-files: depends_on, because triage of note risk-peer-key-files: its own wait, the wait the triage line names, and the end of the docs/security.md chain
- 12-26 16:33 board-write by ly:triage: changed T12 risk-peer-key-files: handle E8 → T12, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because triage of note risk-peer-key-files: an enhancement note becomes a darn task, profile solid for a security bound that deletes key files
- 12-26 16:31 board-write by ly:orch: created E8 risk-peer-key-files (note), because The operator answered U5 on 2026-12-26: accept eleven risks, refuse 1, 2, 3 and 8.

## accepted-risks-on-page

- 12-26 16:32 run-start by ly:DOBBY: started the run's first pass
- 12-26 16:32 board-write by ly:orch: changed T4 accepted-risks-on-page: released, status draft → none, because The operator answered U5 on 2026-12-26: accept eleven risks, refuse 1, 2, 3 and 8.
- 12-26 16:31 board-write by ly:orch: created T4 accepted-risks-on-page (task), because The operator answered U5 on 2026-12-26: accept eleven risks, refuse 1, 2, 3 and 8.

## U5 accept-open-security-risks

- 12-26 16:32 board-write by ly:orch: changed U5 accept-open-security-risks: status none → done, because The operator answered U5 on 2026-12-26: accept eleven risks, refuse 1, 2, 3 and 8. Filed as accepted-risks-on-page and four risk notes.
- 12-26 10:23 board-write by ly:triage: changed U5 accept-open-security-risks: triage_skip, because accept-open-security-risks: board entry-types makes a user note no task, and triage-rules skips a note that needs much operator input

## U1 step-snake-goal-trial-q-f218c3f3

- 12-26 16:29 board-write by ly:orch: changed U1 step-snake-goal-trial-q-f218c3f3: status none → done, because The operator approved the Snake goal at 2026-12-26T16:25:50Z, and start-goal ran at 17:27; question #11871 is answered.
- 12-26 15:24 board-write by ly:triage: changed U1 step-snake-goal-trial-q-f218c3f3: triage_skip, because note step-snake-goal-trial-q-f218c3f3: lym board entry-types makes a user note never a task, and its step needs the operator

## P5 csharp-runs

- 12-26 16:29 board-write by ly:orch: removed P5 csharp-runs, because The operator asked whether the finished project can go; the trial (6fec5e463) and the fixes of both its faults (f83775ec5, 47f2b2b06) have landed, and it has no member left.
- 12-25 20:40 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row

## farm-run-tier-language

- 12-26 16:18 run-start by ly:DOBBY: started the run's first pass
- 12-26 15:03 board-write by ly:orch: changed T9 farm-run-tier-language: depends_on, because Both change internal/peercli, lymnet/farmserve and docs/gate-farm.md
- 12-26 14:39 board-write by ly:orch: changed T9 farm-run-tier-language: body, because operator 2026-12-26: any language lym is ever extended with, not a fixed list
- 12-26 14:38 board-write by ly:orch: changed T9 farm-run-tier-language: released, status draft → none, because operator 2026-12-26: go on with several languages in one hub, the rest left to the orch
- 12-26 14:38 board-write by ly:orch: changed T9 farm-run-tier-language: body, because operator 2026-12-26: lym must handle any mix of languages, Go included
- 12-26 14:38 board-write by ly:orch: created T9 farm-run-tier-language (task), because operator 2026-12-26: yes to the design and to skipping, and the rest left to the orch

## T2 goal-setup-step-first

- 12-26 16:09 board-write by ly:orch: changed T2 goal-setup-step-first: profile none → solid, recipe none → darn, because touches the triage state every beam uses, so it needs more review than light
- 12-26 16:08 board-write by ly:orch: created T2 goal-setup-step-first (task), because operator, 2026-12-26: yes to filing in P2 that such a step stands inside the project, and that it must not wait for the autonomy module

## U4 septim-gaming-mode-setup

- 12-26 15:54 board-write by ly:orch: changed U4 septim-gaming-mode-setup: body, brief, title, because farm-window-levels landed as 1c01750a9d4c: the farm window now sets a remembered thread count, 24 as the operator settled on 2026-12-26
- 12-26 14:45 board-write by ly:orch: changed U4 septim-gaming-mode-setup: body, because operator 2026-12-26: this game runs fine beside the farm
- 12-25 19:28 board-write by ly:orch: changed U4 septim-gaming-mode-setup: body, because The landed wsl-lan-announce lists hand checks no note asked for; board tidy 20261225T192651Z
- 12-25 18:22 board-write by ly:triage: changed U4 septim-gaming-mode-setup: triage_skip, because septim-gaming-mode-setup is type user, which lym board entry-types never makes a task, and its steps need the operator
- 12-25 18:22 board-write by ly:orch: created U4 septim-gaming-mode-setup (note), because operator 2026-12-25: what needs their manual input goes in as user notes for tomorrow

## farm-window-levels

- 12-26 15:54 landing by ly:DOBBY: farm-window-levels: landed as 1c01750a9d4c
- 12-26 15:41 settle by ly:RELAY: dropped the run-watch item of farm-window-levels, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-26 15:41 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-26 15:41 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-26 15:41 settle by arbiter: circling continue: Code-Bouncer round 1, because Ruling on F3: a thread count picked while a listed program runs stands in place of gaming mode's CPUs only; gaming mode's slot limit stays until the program ends. The record lets the picked count win and names no slots, and a pick that holds the farm back further must not give it more run slots.
- 12-26 15:07 settle by ly:orch: decision add: The farm has one remembered thread count, chosen in the farm window; lym picks which threads a count means, by whole CCD and whole core; Gaming mode stays automatic and only ever lowers the count, because The operator decided it on 2026-12-26: a steady 24 of 32 threads suits everyday use on their farm machine, they must be able to go down to one CCD and up to the whole CPU from the farm's console, and the farm must remember between its runs what was last configured.; The operator must be able to hold the farm to CCD1 alone and thinks in thread counts, and whole cores left free help the programs they use more than single sibling threads.; The operator wants throttling to be automatic for the games that need it, and a choice by hand beside it.
- 12-26 15:03 run-start by ly:DOBBY: started the run's first pass
- 12-26 15:03 board-write by ly:orch: changed T2 farm-window-levels: released, status draft → none, because Approved by the operator on 2026-12-26
- 12-26 15:03 board-write by ly:orch: created T2 farm-window-levels (task), because The operator approved it on 2026-12-26: levels in the farm window, showing the share right now

## unattended-nights

- 12-26 15:28 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-26 13:26 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-26 13:15 board-write by ly:orch: changed P3 unattended-nights: body, because septim-six-gates has landed, so the body names its finding and what follows it
- 12-26 12:34 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-26 09:59 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-26 09:47 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-26 09:36 board-write by ly:orch: changed P3 unattended-nights: body, because the operator decided how P3 ends, 2026-12-26
- 12-25 19:03 settle by ly:AUTONOMY: mailed ly:orch the draft-offer item with its orch instruction, because the orch verdict of the item's row
- 12-25 18:52 settle by ly:AUTONOMY: offered the draft offer of unattended-nights in one batched draft-offer item, because its entries stood unchanged for the quiet window

## tier-names-its-language

- 12-26 15:22 run-start by ly:DOBBY: started the run's first pass
- 12-26 14:39 board-write by ly:orch: changed T5 tier-names-its-language: body, because operator 2026-12-26: any language lym is ever extended with, not a fixed list
- 12-26 14:38 board-write by ly:orch: changed T5 tier-names-its-language: released, status draft → none, because operator 2026-12-26: go on with several languages in one hub, the rest left to the orch
- 12-26 14:38 board-write by ly:orch: changed T5 tier-names-its-language: body, because operator 2026-12-26: lym must handle any mix of languages, Go included
- 12-26 14:38 board-write by ly:orch: created T5 tier-names-its-language (task), because operator 2026-12-26: yes to the design and to skipping, and the rest left to the orch

## T3 run-fault-trial

- 12-26 15:16 board-write by ly:orch: changed T3 run-fault-trial: depends_on, because Both trials use the hub lyt
- 12-26 12:22 board-write by ly:orch: changed T3 run-fault-trial: depends_on, because operator 2026-12-26: the memory of Septim is not faulty, no memory test
- 12-26 09:35 board-write by ly:orch: changed T3 run-fault-trial: body, parked, because the operator settled the details of P3 on 2026-12-26; it stays a draft until the memory test and the deploy
- 12-25 19:04 board-write by ly:orch: changed T3 run-fault-trial: parked, because the operator asked to park it so that auto does not offer it
- 12-25 18:33 board-write by ly:orch: changed T3 run-fault-trial: depends_on, because the trial tests these fixes, so they land first

## F2 sandbox-repos-merge

- 12-26 14:50 board-write by ly:orch: changed F2 sandbox-repos-merge: body, because operator 2026-12-26: sbone becomes mono, during the sandbox cleanup
- 12-26 14:48 board-write by ly:orch: changed F2 sandbox-repos-merge: body, brief, title, because operator 2026-12-26: sbone stays alone, the rest go into one
- 12-25 20:07 board-write by ly:orch: changed F2 sandbox-repos-merge: body, because The question of several languages is its own note now
- 12-25 20:07 board-write by ly:orch: changed F2 sandbox-repos-merge: depends_on, because One sandbox hub for several languages needs a hub that supports them; agreed by the operator on 2026-12-25
- 12-25 19:59 board-write by ly:orch: created F2 sandbox-repos-merge (note), because The operator asked for the note and for it to be parked

## run-one-named-tier3-test

- 12-26 14:43 run-start by ly:DOBBY: started the run's first pass
- 12-26 13:32 board-write by ly:orch: changed T8 run-one-named-tier3-test: released, status draft → none, because Triage 11844: waits are set, no operator hold
- 12-26 13:32 board-write by ly:orch: changed T8 run-one-named-tier3-test: depends_on, because All change internal/gatecli
- 12-26 13:32 board-write by ly:orch: changed T8 run-one-named-tier3-test: profile none → solid, recipe none → darn, because A gate rule and a config key
- 12-26 13:32 board-write by ly:orch: changed T8 run-one-named-tier3-test: handle E5 → T8, kind note → task, status none → draft, because Triage 11844: a group of one
- 12-26 13:32 board-write by ly:orch: changed E5 run-one-named-tier3-test: body, project none → unattended-nights, touches, because Triage 11844 handed the choice on: billed tiers stay the operator's, so only a hub whose tier 3 is not billed gets the one-test call

## gate-fixer-commit-unannounced

- 12-26 14:43 landing by ly:DOBBY: gate-fixer-commit-unannounced: landed as 6f69a7e1fd33
- 12-26 14:25 run-start by ly:DOBBY: started the run's first pass
- 12-26 13:32 board-write by ly:orch: changed T4 gate-fixer-commit-unannounced: released, status draft → none, because Triage 11844: waits are set, no operator hold in the body
- 12-26 13:32 board-write by ly:orch: changed T4 gate-fixer-commit-unannounced: depends_on, because All change internal/gatecli
- 12-26 13:31 board-write by ly:orch: changed T4 gate-fixer-commit-unannounced: project none → unattended-nights, because Triage 11844: a fault that can stop a run belongs in the project for unattended nights
- 12-26 13:30 board-write by ly:triage: changed T4 gate-fixer-commit-unannounced: body, handle B3 → T4, issues, kind note → task, labels, profile none → solid, recipe none → darn, status none → draft, title, touches; merged E7 report-gate-send-figures into gate-fixer-commit-unannounced; merged B8 vet-toolchain-crash-unseen into gate-fixer-commit-unannounced, because notes gate-fixer-commit-unannounced, report-gate-send-figures and vet-toolchain-crash-unseen all change lym gate test; bundled by package, darn solid for a bundle

## chore-note-type

- 12-26 14:28 settle by ly:orch: decision add: A chore's filing time can be chosen, and its line shows it, because The operator said in chat on 2026-12-26 that a chore must show when it is filed and that the time must be possible to choose. The forms, local time and the make-up rule are the orch's reading of that.
- 12-26 14:26 run-start by ly:DOBBY: started the run's first pass
- 12-26 14:26 board-write by ly:orch: changed T1 chore-note-type: released, status draft → none, because operator approved it in chat 2026-12-26
- 12-26 14:26 board-write by ly:orch: created T1 chore-note-type (task), because operator approved the design in chat 2026-12-26

## T6 open-studies-weekly-2026w52

- 12-26 14:27 board-write by ly:orch: removed T6 open-studies-weekly-2026w52, because placeholder has served: week 52 is stamped
- 12-26 14:26 board-write by ly:orch: created T6 open-studies-weekly-2026w52 (task), because the monthly round landed 2026-12-26, so week 52 needs no second one

## T5 docs-check-weekly-2026w52

- 12-26 14:27 board-write by ly:orch: removed T5 docs-check-weekly-2026w52, because placeholder has served: week 52 is stamped
- 12-26 14:26 board-write by ly:orch: created T5 docs-check-weekly-2026w52 (task), because the monthly round landed 2026-12-26, so week 52 needs no second one

## E4 open-studies-weekly

- 12-26 14:26 board-write by operator: changed E4 open-studies-weekly: recur_filed, because recurring note open-studies-weekly owes a task for the period at 2026-12-26T14:26:51Z
- 12-26 14:26 board-write by ly:orch: changed E4 open-studies-weekly: recur, because operator 2026-12-26: once a month is too seldom
- 12-26 14:26 board-write by ly:orch: renamed open-studies-monthly to open-studies-weekly, because operator 2026-12-26: weekly in place of monthly

## E3 docs-check-weekly

- 12-26 14:26 board-write by operator: changed E3 docs-check-weekly: recur_filed, because recurring note docs-check-weekly owes a task for the period at 2026-12-26T14:26:51Z
- 12-26 14:26 board-write by ly:orch: changed E3 docs-check-weekly: recur, because operator 2026-12-26: once a month is too seldom
- 12-26 14:26 board-write by ly:orch: renamed docs-check-monthly to docs-check-weekly, because operator 2026-12-26: weekly in place of monthly

## farm-no-verdict-wait

- 12-26 14:25 landing by ly:DOBBY: farm-no-verdict-wait: landed as 78580f59559f
- 12-26 13:58 run-start by ly:DOBBY: started the run's first pass
- 12-26 13:32 board-write by ly:orch: changed T2 farm-no-verdict-wait: released, status draft → none, because Triage 11844: waits are set, no operator hold in the body
- 12-26 13:31 board-write by ly:orch: changed T2 farm-no-verdict-wait: depends_on, because Both change internal/gatecli
- 12-26 13:31 board-write by ly:orch: changed T2 farm-no-verdict-wait: project none → unattended-nights, because Triage 11844: a fault that can stop a run belongs in the project for unattended nights
- 12-26 13:30 board-write by ly:triage: changed T2 farm-no-verdict-wait: body, handle B1 → T2, issues, kind note → task, labels, profile none → solid, recipe none → darn, status none → draft, title, touches; merged B7 budget-halt-reason-truncated into farm-no-verdict-wait, because notes farm-no-verdict-wait and budget-halt-reason-truncated both change how a run halts on its gate; bundled by package, darn solid for a bundle

## farm-disk-storage

- 12-26 13:55 settle by ly:RELAY: dropped the run-watch item of farm-disk-storage, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-26 13:55 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-26 13:55 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-2
- 12-26 13:54 settle by arbiter: circling accept: Code-Bouncer round 2, because F2 (F15 of round 1) ruled as no change to the setup scripts: the disk root lies below the install directory the Windows script already makes, the server makes the root itself, and no statement in the script is made false. F1 is no BLOCKING finding and its ruled fix is in c6872fa92 and de0e16642, whose packages and guards pass. The round is at the hard cap and leaves no fixer work.
- 12-26 13:41 settle by ly:RELAY: dropped the run-watch item of farm-disk-storage, whose run left the stop it tells, because the run's state, read again before the forward, no longer stands at the stop the item tells
- 12-26 13:41 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-26 13:41 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-26 13:41 settle by arbiter: circling continue: Code-Bouncer round 1, because F9 ruled in scope: the entry says nothing stays on disk longer than one day after its last use and that an unlinked peer's files go, so a server whose machine drops its farm role empties its disk root before the peer service stops it; lym peer leave keeps ending the server at once, and its answer and docs/gate-farm.md name the step. F15 ruled as no change: no step or statement of the setup scripts is made wrong by the disk root, and a comment-only edit would have every WSL farm machine run its Windows script again.
- 12-26 12:44 run-start by ly:DOBBY: started the run's first pass
- 12-26 12:44 board-write by ly:orch: changed T1 farm-disk-storage: released, status draft → none, because the operator settled the design in chat 2026-12-26
- 12-26 12:44 board-write by ly:orch: created T1 farm-disk-storage (task), because operator decision in chat 2026-12-26: disk by default, RAM per hub, one day, 200 GB

## sandbox-worktree-from-task

- 12-26 13:32 run-start by ly:DOBBY: started the run's first pass
- 12-26 13:32 board-write by ly:orch: changed T7 sandbox-worktree-from-task: released, status draft → none, because Triage 11844: waits are set, no operator hold in the body
- 12-26 13:31 board-write by ly:orch: changed T7 sandbox-worktree-from-task: project none → unattended-nights, because Triage 11844: a fault that can stop a run belongs in the project for unattended nights
- 12-26 13:31 board-write by ly:triage: changed T7 sandbox-worktree-from-task: body, handle E6 → T7, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because note sandbox-worktree-from-task, an enhancement, is a darn task of its own that states the limit

## B4 cold-fixer-false-all-fixed

- 12-26 13:32 board-write by ly:orch: removed B4 cold-fixer-false-all-fixed, because Fixed on main: the gate runs again before it passes the fixer reply on and labels the reply as older than that run; triage checked the code
- 12-26 13:30 board-write by ly:triage: changed B4 cold-fixer-false-all-fixed: triage_skip, because already fixed on main

## B2 cpu-budget-noise-halts-run

- 12-26 13:32 board-write by ly:orch: removed B2 cpu-budget-noise-halts-run, because Fixed on main by b8f664df9: a CPU-only rise on a WSL farm passes, and so does a rise in an untouched package; triage checked the code
- 12-26 13:30 board-write by ly:triage: changed B2 cpu-budget-noise-halts-run: triage_skip, because already fixed on main for the observed farm

## T6 quarry-move-scratch-destination

- 12-26 13:32 board-write by ly:orch: changed T6 quarry-move-scratch-destination: released, status draft → none, because Triage 11844: waits are set, no operator hold in the body
- 12-26 13:31 board-write by ly:orch: changed T6 quarry-move-scratch-destination: project none → unattended-nights, because Triage 11844: a fault that can stop a run belongs in the project for unattended nights
- 12-26 13:30 board-write by ly:triage: changed T6 quarry-move-scratch-destination: handle B5 → T6, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because note quarry-move-scratch-destination, a bug still open in internal/quarrycli/move.go, is a darn task of its own

## tackler-detached-chain-head

- 12-26 13:32 run-start by ly:DOBBY: started the run's first pass
- 12-26 13:32 board-write by ly:orch: changed T5 tackler-detached-chain-head: released, status draft → none, because Triage 11844: waits are set, no operator hold in the body
- 12-26 13:31 board-write by ly:orch: changed T5 tackler-detached-chain-head: project none → unattended-nights, because Triage 11844: a fault that can stop a run belongs in the project for unattended nights
- 12-26 13:30 board-write by ly:triage: changed T5 tackler-detached-chain-head: body, handle B6 → T5, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because note tackler-detached-chain-head, a bug, is a darn task of its own; 54a7eba4d fixed only the rewrite part

## T4 describe-reads-earlier-text

- 12-26 13:29 board-write by operator: removed T4 describe-reads-earlier-text
- 12-26 13:16 run-start by ly:DOBBY: started the run's first pass
- 12-26 10:54 board-write by ly:triage: changed T4 describe-reads-earlier-text: released, status draft → none, because triage release of the darn task made from note describe-reads-earlier-text
- 12-26 10:54 board-write by ly:triage: changed T4 describe-reads-earlier-text: depends_on, because triage: chain after wake-notice-flood, which shares the goal-evaluation wait and internal/landingshed
- 12-26 10:54 board-write by ly:triage: changed T4 describe-reads-earlier-text: depends_on, because triage: the waits the triage line names for note describe-reads-earlier-text
- 12-26 10:54 board-write by ly:triage: changed T4 describe-reads-earlier-text: handle E5 → T4, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because triage of note describe-reads-earlier-text: an enhancement note becomes a light darn task (lym board entry-types)
- 12-26 10:53 board-write by ly:orch: created E5 describe-reads-earlier-text (note), because two runs asked the same question on 2026-12-26: pattern-shorten and flaky-tests-weekly-2026w52

## wake-notice-flood

- 12-26 13:16 landing by ly:DOBBY: wake-notice-flood: landed as 744b873453a8
- 12-26 12:43 run-start by ly:DOBBY: started the run's first pass
- 12-26 12:08 board-write by ly:orch: changed T2 wake-notice-flood: depends_on, because both change internal/dobbyengine; the gate fallback goes first, as the operator asked for it
- 12-26 09:48 board-write by ly:orch: changed T2 wake-notice-flood: released, status draft → none, because offer 11738 of project unattended-nights: body read, no operator hold, no wait on the farm or a disabled tool
- 12-26 09:48 board-write by ly:orch: changed T2 wake-notice-flood: depends_on, because offer 11738: overlaps these three in internal/dobbyengine
- 12-26 08:35 board-write by ly:triage: changed T2 wake-notice-flood: handle B1 → T2, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because triage of note wake-notice-flood: a bug becomes a darn task, profile solid for several bugs in one note
- 12-26 08:35 board-write by ly:orch: created B1 wake-notice-flood (note), because the operator asked on 2026-12-26 for a note on the notices the orchs get after a wake

## T6 goal-project-sta-followup-808d44

- 12-26 13:14 board-write by ly:orch: removed T6 goal-project-sta-followup-808d44, because Its work landed with goal-evaluation (2cddf7803): goalWorkOf ends the work on a reached goal and on evaluations without progress, and the four texts name it; checked in the code
- 12-26 11:45 board-write by ly:orch: changed T6 goal-project-sta-followup-808d44: released, status draft → none, because draft offer for goal-driven-projects: body read, no operator hold, no feature label, no farm or tool wait
- 12-26 11:45 board-write by ly:orch: changed T6 goal-project-sta-followup-808d44: depends_on, because draft offer for goal-driven-projects: overlaps the three on internal/dobbyengine and contracts/orchrole or by their run paths, and needs the reached-goal record of goal-evaluation
- 12-26 11:33 board-write by ly:triage: changed T6 goal-project-sta-followup-808d44: handle E5 → T6, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because triage of note goal-project-sta-followup-808d44: an enhancement note alone in its group becomes a darn task, profile light
- 12-26 11:32 board-write by operator: created E5 goal-project-sta-followup-808d44 (note)

## R1 farm-disk-measure

- 12-26 12:48 board-write by ly:orch: changed R1 farm-disk-measure: body; merged F1 septim-six-gates-decisions into farm-disk-measure, because The three questions of septim-six-gates rest on files held in RAM, and farm-disk-storage makes disk the default, so they are decided from the disk figures
- 12-26 12:44 board-write by ly:orch: created R1 farm-disk-measure (note), because operator decision in chat 2026-12-26: the disk is measured against RAM

## goal-evaluation-followup-0364af

- 12-26 12:47 run-start by ly:DOBBY: started the run's first pass
- 12-26 12:47 board-write by ly:orch: changed T8 goal-evaluation-followup-0364af: released, status draft → none, because Draft offer 11833: goal-evaluation has landed as 2cddf7803, the body holds no operator hold, and its paths meet no open task
- 12-26 12:35 board-write by ly:triage: changed T8 goal-evaluation-followup-0364af: body, handle E5 → T8, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because note goal-evaluation-followup-0364af alone: an enhancement note becomes a darn task, profile solid since it spans a darn setting, a recipe row and the profile (lym board entry-types)
- 12-26 12:34 board-write by operator: created E5 goal-evaluation-followup-0364af (note)

## septim-six-gates

- 12-26 12:46 landing by ly:DOBBY: septim-six-gates: landed as c66ba11a88a7
- 12-26 12:43 settle by ly:RELAY: relayed ly:orch's answer to question #11822 to ly:septim-six-gates:darn, because the orch answered the forward of the question
- 12-26 12:43 settle by ly:RELAY: handed question #11822 on to ly:orch, because the answerer escalated: The case "needs a view across runs" holds: the figures are measurements of Septim that the run's records do not hold. The asker wants the memory peaks from 2026-12-26T12:33:00Z to 12:36:40Z, the peak of programs without the RAM root, any OOM kill, and that programs figure for the warm-up, round A and the idle farm. The board entry says of the writer: "It does not log in to Septim: it asks the parent for the peak memory of WSL and the CPUs the farm was allowed during each round." The samples.txt under .scratch/rounds that I looked at records load, free space of the RAM root and farm holders, not memory, and the decision record states no peak. The parent has to read these from Septim and send them to ly:septim-six-gates:darn.
- 12-26 12:43 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-26 12:43 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-26 12:43 settle by ly:RELAY: batched the held-turn notice #11823 of ly:septim-six-gates:darn, because an answerer works on its question #11822
- 12-26 12:42 settle by ly:RELAY: started an answerer for question #11822 from ly:septim-six-gates:darn, because an answerer reads the run's records before its question reaches the orch
- 12-26 12:32 settle by ly:RELAY: relayed ly:orch's answer to question #11811 to ly:septim-six-gates:darn, because the orch answered the forward of the question
- 12-26 12:32 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-26 12:32 settle by ly:orch: decision add: One round of four replaces the second round of six, because Round C filled the RAM root: five of six tier2 runs lost their verdict to 'no space left on device', and another task's run did too. The cause is space, so a repeat of six would cost other tasks' runs again and tell nothing new. Four tells whether one more than three fits, which the slot count hangs on.
- 12-26 12:32 settle by ly:RELAY: handed question #11811 on to ly:orch, because the answerer escalated: The run's records do not answer this, and each item falls under a hand-on case. (1) The peak WSL memory and any OOM kill for round C, 2026-12-26T12:21:38Z to 12:31:07Z (above all 12:21:48Z to 12:24:50Z), must come from the parent: the entry says the writer "asks the parent for the peak memory of WSL and the CPUs the farm was allowed during each round". (2) and (3) Dropping round D and running one round of four instead is a design choice the record leaves open and changes the run's scope: the entry's "What to run" asks for "six at once, two rounds" and names no round of four. The asker recommends both changes and asks for them to be recorded, on the ground that round C ran the RAM root out of space and cost another task's tier1 its verdict, so a repeat of six would likely do the same, and four carries the same risk. It counts 13 of 19 calls used and 17 in all with four; the entry states "18 gate calls at most", so check that count. (4) Whether Septim is free is not in the records: the entry says "Before each round the writer asks the parent whether Septim is free, and waits for the answer." No round may start until the orch has answered that.
- 12-26 12:32 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-26 12:32 settle by ly:RELAY: started an answerer for question #11811 from ly:septim-six-gates:darn, because an answerer reads the run's records before its question reaches the orch
- 12-26 12:22 settle by ly:orch: decision add: Septim's memory counts as sound, because Operator, 2026-12-26: the RAM is not faulty; they play much on that machine and would have noticed.
- 12-26 12:21 settle by ly:RELAY: batched the held-turn notice #11806 of ly:septim-six-gates:darn, because its last question was answered at 2026-12-26T12:21:31Z and it has posted nothing since
- 12-26 12:21 settle by ly:RELAY: relayed ly:orch's answer to question #11803 to ly:septim-six-gates:darn, because the orch answered the forward of the question
- 12-26 12:21 settle by ly:RELAY: handed question #11803 on to ly:orch, because the answerer escalated: The records answer neither part, so this goes to the orch as a view outside the run's records, and as doubt. Whether Septim is free now is the parent's to say before each round (decision-record.md line 12: "Before each round the writer asks the parent whether Septim is free, and waits for the answer."). The round B peak memory of WSL and the CPUs the farm was allowed also come from the parent (line 35: "it asks the parent for the peak memory of WSL and the CPUs the farm was allowed during each round."). The record does ask for six at once, two rounds (line 30), but it states no rule for the risk that WSL runs out of memory and takes other tasks' farm runs down with it. Accepting that risk for round C is a call for the orch or the operator. Darn also says it waits for an answer after C before it starts D, whatever C gives.
- 12-26 12:21 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-26 12:20 settle by ly:RELAY: started an answerer for question #11803 from ly:septim-six-gates:darn, because an answerer reads the run's records before its question reaches the orch
- 12-26 12:17 settle by ly:RELAY: relayed ly:orch's answer to question #11796 to ly:septim-six-gates:darn, because the orch answered the forward of the question
- 12-26 12:17 settle by ly:RELAY: handed question #11796 on to ly:orch, because the answerer escalated: The run's records answer none of the three parts, and each needs a view across runs, the orch's case. (1) The board entry septim-six-gates has the writer ask the parent before each round whether Septim is free and wait for the answer ("Before each round the writer asks the parent whether Septim is free, and waits for the answer."), and Septim may be used only while the operator is not playing there; whether that holds before round B is not in the records. (2) The entry has the writer ask the parent for the peak memory of WSL and the CPUs the farm was allowed during each round ("it asks the parent for the peak memory of WSL and the CPUs the farm was allowed during each round"); the figures for the warm-up and round A (also shared memory, swap, load, OOM kills and busy Windows programs) are not in the records. (3) Holding other tasks' farm runs during rounds B, C and D concerns other runs' state and the start queue; neither the entry nor the decision record states anything on it, and the entry says the rounds start with no wait for a quiet machine. The decision record has no Added after Discussion entry and the run has no plan.
- 12-26 12:17 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-26 12:17 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-26 12:17 settle by ly:RELAY: batched the held-turn notice #11797 of ly:septim-six-gates:darn, because an answerer works on its question #11796
- 12-26 12:16 settle by ly:RELAY: started an answerer for question #11796 from ly:septim-six-gates:darn, because an answerer reads the run's records before its question reaches the orch
- 12-26 12:11 settle by ly:RELAY: relayed ly:orch's answer to question #11778 to ly:septim-six-gates:darn, because the orch answered the forward of the question
- 12-26 12:11 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-26 12:10 settle by ly:RELAY: handed question #11778 on to ly:orch, because the answerer escalated: The records do not answer items 1 and 5, which need a view across runs and the operator's use of Septim, so I hand the whole question on. Item 1: the entry says "it may use the whole of Septim, but only while the operator is not playing there" and "Before each round the writer asks the parent whether Septim is free, and waits for the answer." Only the parent can say whether round A may start now. Item 5: the entry says "it asks the parent for the peak memory of WSL and the CPUs the farm was allowed during each round", so the parent has to take those readings and tell the writer when the reading is ready. Swap, load average and other busy programs go beyond those two figures; the entry's Report section does ask for "the load during each round", and it says to say so "Where another program holds the farm to fewer CPUs". What the records settle on the rest, for the orch to pass on: item 2: no 19th call, since the entry says "That is 18 gate calls at most". Item 3: the entry says the writer runs the calls "from its own pane, in throwaway worktrees of their own", which covers creating throwaway worktrees at 1087ffa43, one of the report's two commits; no path is named in the entry or the record, and the project instructions bar .scratch, .lym and _lym. Item 4: the entry says the calls are "started at once in each round"; neither the record nor the report's lines on the earlier pairs say how they were started, so whether xargs -P may be used against the writer's one-call-at-a-time rule is for the orch. The timed-host rule gives --host farm for these calls, which matches the entry.
- 12-26 12:10 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-26 12:10 settle by ly:RELAY: started an answerer for question #11778 from ly:septim-six-gates:darn, because an answerer reads the run's records before its question reaches the orch
- 12-26 12:08 run-start by ly:DOBBY: started the run's first pass
- 12-26 12:08 board-write by ly:orch: changed T5 septim-six-gates: depends_on, because operator 2026-12-26: the measurement goes before the memory test
- 12-26 12:08 board-write by ly:orch: changed T5 septim-six-gates: body, because operator 2026-12-26: measure before the memory test; the farm is turned on for it
- 12-26 09:35 board-write by ly:orch: changed T5 septim-six-gates: released, status draft → none, because the operator approved it on 2026-12-26; its wait on the memory test holds it until then
- 12-26 09:35 board-write by ly:orch: changed T5 septim-six-gates: body, parked, because the operator settled the details of P3 on 2026-12-26
- 12-25 19:04 board-write by ly:orch: changed T5 septim-six-gates: parked, because the operator asked to park it so that auto does not offer it

## goal-evaluation

- 12-26 12:34 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-26 12:34 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-26 12:34 settle by arbiter: circling accept: Code-Bouncer round 1, because Ruling on F9: the shipped instruction, which tells the evaluator to change no file and commit nothing, is the guard this task delivers; the profile stays as it is, and a halt on a changed path is follow-up work. No fixer work is left, F1 is verified fixed and the live gate is not red.
- 12-26 11:37 run-start by ly:DOBBY: started the run's first pass
- 12-26 10:17 board-write by ly:orch: changed T12 goal-evaluation: depends_on, because both change contracts/stencils
- 12-26 10:17 board-write by ly:orch: changed T12 goal-evaluation: body, because operator left the choices of U6 to the orch 2026-12-26; choice 2 taken
- 12-26 09:14 board-write by ly:orch: changed T12 goal-evaluation: released, status draft → none, because The operator approved the task and its release on 2026-12-26
- 12-26 09:14 board-write by ly:orch: created T12 goal-evaluation (task), because Last of the five goal project tasks the operator approved on 2026-12-26

## bisect-test-fixer-fake

- 12-26 12:28 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-26 12:28 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-26 12:28 settle by arbiter: circling accept: Code-Bouncer round 1, because Ruling on F1: the worded reason in the Loosened-Check trailer of 717dad672 stands in place of a measured cause. The decision record's added entry asks for the removal and accepts its cost, and the count the old assertion read was a field of the deleted fake. F2 is fixed in 5e017f266. No BLOCKING finding is open and the live gate is not red, so no fixer work is left.
- 12-26 12:14 settle by ly:RELAY: relayed the answerer's answer to question #11791 to ly:bisect-test-fixer-fake:darn, because the answerer answered within the run's records
- 12-26 12:14 settle by ly:RELAY: recorded the answerer's decision "No bug fixed: the change is test-only and removes a fake of the seat engine" on question #11791 from ly:bisect-test-fixer-fake:darn, because the run's records settle the call, so lym recorded it and the orch reads it in the batched report; it rests on: decision-record.md, ## Goal, line 4 ("The type stands in for `internal/seatengine` ... The comment is corrected; the fake stands.") and line 8 ("or end the phase before the fixer starts and drop the fake. The phase must still hold that a culprit leader lands nothing, that its merge record names the chain base and that its failure record names the first chain commit.").
- 12-26 12:14 settle by ly:RELAY: batched the held-turn notice #11793 of ly:bisect-test-fixer-fake:darn, because an answerer works on its question #11791
- 12-26 12:14 settle by ly:RELAY: started an answerer for question #11791 from ly:bisect-test-fixer-fake:darn, because an answerer reads the run's records before its question reaches the orch
- 12-26 12:11 run-start by ly:DOBBY: started the run's first pass
- 12-26 10:43 board-write by ly:triage: changed T1 bisect-test-fixer-fake: released, status draft → none, because Release of the darn task made from bug note bisect-test-fixer-fake; no hold, not a feature
- 12-26 10:43 board-write by ly:triage: changed T1 bisect-test-fixer-fake: depends_on, because Waits named on bisect-test-fixer-fake by its triage listing
- 12-26 10:43 board-write by ly:triage: changed T1 bisect-test-fixer-fake: handle B1 → T1, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because Lone bug note bisect-test-fixer-fake; entry-types makes a bug a darn task, profile light for a test-only change

## U1 septim-memory-test

- 12-26 12:22 board-write by ly:orch: removed U1 septim-memory-test, because operator 2026-12-26: the RAM is absolutely not faulty, they play much on that machine and would have noticed

## T7 landing-gate-fallback

- 12-26 12:08 board-write by ly:orch: changed T7 landing-gate-fallback: depends_on, because both change internal/dobbyengine
- 12-26 12:08 run-start by ly:DOBBY: started the run's first pass
- 12-26 12:08 board-write by ly:orch: changed T7 landing-gate-fallback: released, status draft → none, because operator decision 2026-12-26 in chat
- 12-26 12:08 board-write by ly:orch: created T7 landing-gate-fallback (task), because operator 2026-12-26: a farm that is down must not hold up the gates

## fixture-kill-wait-flake

- 12-26 12:03 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-26 11:54 settle by ly:RELAY: relayed the answerer's answer to question #11772 to ly:fixture-kill-wait-flake:darn, because the answerer answered within the run's records
- 12-26 11:54 settle by ly:RELAY: recorded the answerer's decision "No test seam: the defect and its fix are both in the test helper waitForFixtureProcessesToExit" on question #11772 from ly:fixture-kill-wait-flake:darn, because the run's records settle the call, so lym recorded it and the orch reads it in the batched report; it rests on: Board entry and record Goal: '`waitForFixtureProcessesToExit` in `internal/loomcli/smoke_helpers_test.go` uses its one `patience` for two waits' and 'Give the second wait its own bound, the `fixtureProcessPatience` every other caller already passes.'
- 12-26 11:53 settle by ly:RELAY: started an answerer for question #11772 from ly:fixture-kill-wait-flake:darn, because an answerer reads the run's records before its question reaches the orch
- 12-26 11:51 run-start by ly:DOBBY: started the run's first pass
- 12-26 10:32 board-write by ly:triage: changed T16 fixture-kill-wait-flake: released, status draft → none, because Release of the task from note fixture-kill-wait-flake: no feature label and no operator hold (triage-rules, releasing a task)
- 12-26 10:32 board-write by ly:triage: changed T16 fixture-kill-wait-flake: depends_on, because The triage line names a wait of note fixture-kill-wait-flake on goal-interview, which touches internal/loomcli
- 12-26 10:32 board-write by ly:triage: changed T16 fixture-kill-wait-flake: handle B1 → T16, kind note → task, profile none → light, recipe none → darn, status none → draft, because Triage of note fixture-kill-wait-flake: a lone bug note becomes a light darn task (board entry-types, by type)

## goal-project-start

- 12-26 11:32 settle by arbiter: driver restep at awaiting of Code-Bouncer: arbiter resume
- 12-26 11:32 settle by arbiter: driver spawn at awaiting of Code-Bouncer: arbiter spawned, to attempt-1
- 12-26 11:32 settle by arbiter: circling accept: Code-Bouncer round 1, because F6 ruled: accept the gap. No record says a goal is reached, and the entry goal-evaluation owns the rule that settles it, so auto off on a reached goal is follow-up work. F1 and F2 are verified fixed, no BLOCKING finding is open and the gate is not red.
- 12-26 10:51 run-start by ly:DOBBY: started the run's first pass
- 12-26 09:14 board-write by ly:orch: changed T10 goal-project-start: released, status draft → none, because The operator approved the task and its release on 2026-12-26
- 12-26 09:14 board-write by ly:orch: created T10 goal-project-start (task), because Fourth of the five goal project tasks the operator approved on 2026-12-26

## F1 changed-symbols-6b5229-decisions

- 12-26 11:07 board-write by ly:orch: changed F1 changed-symbols-6b5229-decisions: status none → done, because declined; drop-changed-symbol-list records it

## drop-changed-symbol-list

- 12-26 11:07 run-start by ly:DOBBY: started the run's first pass
- 12-26 11:07 board-write by ly:orch: changed T6 drop-changed-symbol-list: released, status draft → none, because operator left the choices to the orch 2026-12-26
- 12-26 11:07 board-write by ly:orch: created T6 drop-changed-symbol-list (task), because operator left every choice to the orch 2026-12-26; the study says no

## T11 pattern-code-disagreements

- 12-26 11:05 board-write by operator: removed T11 pattern-code-disagreements
- 12-26 10:36 run-start by ly:DOBBY: started the run's first pass
- 12-26 10:32 board-write by ly:orch: changed T11 pattern-code-disagreements: released, status draft → none, because operator left the choices to the orch 2026-12-26
- 12-26 10:31 board-write by ly:orch: created T11 pattern-code-disagreements (task), because left open by pattern-shorten e779db993; waits over PATTERN.md

## bridge-first-send-flake

- 12-26 10:58 run-start by ly:DOBBY: started the run's first pass
- 12-26 10:34 board-write by ly:triage: changed T17 bridge-first-send-flake: released, status draft → none, because triage: release of the darn task made from note bridge-first-send-flake, no feature label and no operator hold
- 12-26 10:33 board-write by ly:triage: changed T17 bridge-first-send-flake: depends_on, because the triage line has note bridge-first-send-flake waiting on flaky-tests-weekly-2026w52
- 12-26 10:33 board-write by ly:triage: changed T17 bridge-first-send-flake: handle B2 → T17, kind note → task, profile none → light, recipe none → darn, status none → draft, because triage of note bridge-first-send-flake: a bug note alone in its packages becomes a darn task of profile light

## T18 view-reexec-port-gap

- 12-26 10:54 board-write by operator: removed T18 view-reexec-port-gap
- 12-26 10:34 run-start by ly:DOBBY: started the run's first pass
- 12-26 10:34 board-write by ly:triage: changed T18 view-reexec-port-gap: released, status draft → none, because triage: release of the darn task made from note view-reexec-port-gap, no feature label and no operator hold
- 12-26 10:33 board-write by ly:triage: changed T18 view-reexec-port-gap: handle B3 → T18, kind note → task, profile none → light, recipe none → darn, status none → draft, because triage of note view-reexec-port-gap: a bug note alone in its packages becomes a darn task of profile light

## flaky-tests-weekly-2026w52

- 12-26 10:53 settle by ly:RELAY: relayed ly:orch's answer to question #11758 to ly:flaky-tests-weekly-2026w52:describe, because the orch answered the forward of the question
- 12-26 10:53 settle by ly:RELAY: handed question #11758 on to ly:orch, because the answerer escalated: The asker wants to read sources beyond its list, and neither the board entry nor the decision record grants that; the describe prompt says "Read only these sources, and use read-only git for the diff:" (.lym/shuttle/3307665a918c550727a4bbaba0eaf8e3/prompt.md, line 60, in the run's worktree), so this is a grant for the orch. I recommend allowing it. The task, quoted under the record's Goal, says "The change description names each test, how often it stood in the lists, its cause and what was done.", and describing only the fixed tests would miss that. The earlier description, _lym/landing/summary-20261226T105224Z.md, has what the asker lacks: a table of the tests already fixed or removed on main with their counts, the two tests still open (a loomcli cleanup test and a slackengine bridge test) with why, and the lock fix traced to the battencli TestHubCatchUpFlow case. It does not give a reason or fixing commit for each row of that table. The board shows follow-up tasks for the two open tests, fixture-kill-wait-flake and bridge-first-send-flake. The asker should check the earlier description against the current diff before reusing its text.
- 12-26 10:53 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-26 10:53 settle by ly:RELAY: started an answerer for question #11758 from ly:flaky-tests-weekly-2026w52:describe, because an answerer reads the run's records before its question reaches the orch
- 12-26 10:17 run-start by ly:DOBBY: started the run's first pass

## goal-interview

- 12-26 10:51 run-start by ly:DOBBY: started the run's first pass
- 12-26 09:14 board-write by ly:orch: changed T7 goal-interview: released, status draft → none, because The operator approved the task and its release on 2026-12-26
- 12-26 09:14 board-write by ly:orch: created T7 goal-interview (task), because Third of the five goal project tasks the operator approved on 2026-12-26

## E1 codex-engine-parity

- 12-26 10:46 board-write by ly:orch: changed E1 codex-engine-parity: body, because the report settled in 3ef975368 names this note as holding the question

## T4 swappable-params-lens-ca1502

- 12-26 10:35 board-write by operator: removed T4 swappable-params-lens-ca1502
- 12-26 10:17 run-start by ly:DOBBY: started the run's first pass
- 12-26 10:17 board-write by ly:orch: changed T4 swappable-params-lens-ca1502: released, status draft → none, because operator left the choices to the orch 2026-12-26
- 12-26 10:17 board-write by ly:orch: changed T4 swappable-params-lens-ca1502: body, touches, because operator left the choices to the orch 2026-12-26; F5 settled here
- 12-26 10:16 board-write by ly:orch: created T4 swappable-params-lens-ca1502 (task), because operator left the choices of U5 to the orch 2026-12-26; choices 1 and 3 taken

## T8 changed-symbols-review-check

- 12-26 10:32 board-write by ly:orch: changed T8 changed-symbols-review-check: released, status draft → none, because operator left the choices to the orch 2026-12-26
- 12-26 10:31 board-write by ly:orch: created T8 changed-symbols-review-check (task), because operator left every choice to the orch 2026-12-26; U6 point 1

## settle-eight-open-studies

- 12-26 10:31 run-start by ly:DOBBY: started the run's first pass
- 12-26 10:31 board-write by ly:orch: changed T1 settle-eight-open-studies: released, status draft → none, because operator left the choices to the orch 2026-12-26
- 12-26 10:31 board-write by ly:orch: created T1 settle-eight-open-studies (task), because operator left every choice to the orch 2026-12-26; the recommendations of U6 taken

## U6 open-studies-choices-202612

- 12-26 10:31 board-write by ly:orch: changed U6 open-studies-choices-202612: status none → done, because operator left every choice to the orch 2026-12-26; recorded in settle-eight-open-studies and changed-symbols-review-check
- 12-26 10:24 board-write by ly:triage: changed U6 open-studies-choices-202612: triage_skip, because open-studies-choices-202612 is type user, which lym board entry-types never makes a task, and its work waits on the operator answering

## T16 open-studies-monthly-202612

- 12-26 10:29 board-write by operator: removed T16 open-studies-monthly-202612
- 12-26 10:17 run-start by ly:DOBBY: started the run's first pass

## T8 farm-cpu-baseline-noise

- 12-26 10:28 board-write by operator: removed T8 farm-cpu-baseline-noise
- 12-26 09:48 run-start by ly:DOBBY: started the run's first pass
- 12-26 09:48 board-write by ly:orch: changed T8 farm-cpu-baseline-noise: released, status draft → none, because offer 11738 of project unattended-nights: body read, no operator hold, no wait on the farm or a disabled tool; no overlap with a running or released task
- 12-25 20:58 board-write by ly:orch: changed T8 farm-cpu-baseline-noise: body, brief, title, because The bench of 2026-12-25 shows the cause and that a limit in Linux removes it
- 12-25 20:10 board-write by ly:orch: changed T8 farm-cpu-baseline-noise: body, because A timing test failed under the same CPU limit, and two more stops came
- 12-25 20:02 board-write by ly:triage: changed T8 farm-cpu-baseline-noise: handle B1 → T8, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because triage of farm-cpu-baseline-noise: a bug note becomes a darn task; solid since it changes which cost rises the gate records and reports
- 12-25 20:02 board-write by ly:orch: created B1 farm-cpu-baseline-noise (note), because Two runs stopped on it on 2026-12-25; gaming mode will cause it by design

## docs-check-monthly-202612

- 12-26 10:17 run-start by ly:DOBBY: started the run's first pass

## darn-prompt-fitting-passages

- 12-26 10:17 run-start by ly:DOBBY: started the run's first pass
- 12-26 10:17 board-write by ly:orch: changed T13 darn-prompt-fitting-passages: released, status draft → none, because operator left the choices to the orch 2026-12-26
- 12-26 10:16 board-write by ly:orch: created T13 darn-prompt-fitting-passages (task), because operator left the choices of U6 to the orch 2026-12-26; choice 5 taken without its bench

## F5 csharp-farm-trial-decisions

- 12-26 10:17 board-write by ly:orch: changed F5 csharp-farm-trial-decisions: status none → done, because operator left the choices to the orch 2026-12-26; each decided, written into swappable-params-lens-ca1502

## T9 security-threat-model-page

- 12-26 10:17 board-write by ly:orch: changed T9 security-threat-model-page: released, status draft → none, because operator left the choices to the orch 2026-12-26
- 12-26 10:16 board-write by ly:orch: created T9 security-threat-model-page (task), because operator left the choices of U6 to the orch 2026-12-26; choice 3 taken; waits on pattern-shorten over PATTERN.md

## U6 cherny-workflow-followup

- 12-26 10:17 board-write by ly:orch: changed U6 cherny-workflow-followup: status none → done, because operator left every choice to the orch 2026-12-26; each is filed, mailed or turned down
- 12-26 10:03 board-write by ly:orch: changed U6 cherny-workflow-followup: body; merged F3 cherny-workflow-study-decisions into cherny-workflow-followup, because tidy 11742: both notes cover the same walk with the operator; the list of choices moves into the user note the operator ordered
- 12-26 09:39 board-write by ly:triage: changed U6 cherny-workflow-followup: triage_skip, because cherny-workflow-followup is of type user, which lym board entry-types never makes a task, and it needs the operator for each idea
- 12-26 09:39 board-write by ly:orch: created U6 cherny-workflow-followup (note), because the operator ordered a follow-up note with this wait in chat, 2026-12-26

## U5 energy-analyzer-followup

- 12-26 10:17 board-write by ly:orch: changed U5 energy-analyzer-followup: status none → done, because operator left every choice to the orch 2026-12-26; each is filed, mailed or turned down
- 12-26 10:03 board-write by ly:orch: changed U5 energy-analyzer-followup: body; merged F1 energy-analyzer-study-decisions into energy-analyzer-followup, because tidy 11742: both notes cover the same walk with the operator; the list of choices moves into the user note the operator ordered
- 12-26 09:39 board-write by ly:triage: changed U5 energy-analyzer-followup: triage_skip, because board entry-types: user is never a task; the step needs the operator's input
- 12-26 09:39 board-write by ly:orch: created U5 energy-analyzer-followup (note), because the operator ordered a follow-up note with this wait in chat, 2026-12-26

## E4 open-studies-monthly

- 12-26 10:16 board-write by ly:orch: created E4 open-studies-monthly (note), because operator left the choices of U6 to the orch 2026-12-26; choice 4 taken, second half

## E3 docs-check-monthly

- 12-26 10:16 board-write by ly:orch: created E3 docs-check-monthly (note), because operator left the choices of U6 to the orch 2026-12-26; choice 4 taken, first half

## E2 flaky-tests-weekly

- 12-26 10:16 board-write by ly:orch: created E2 flaky-tests-weekly (note), because operator left the choices of U6 to the orch 2026-12-26; choice 1 taken

## T9 land-pull-in-flight-landing

- 12-26 10:15 board-write by operator: removed T9 land-pull-in-flight-landing
- 12-26 09:48 board-write by ly:orch: changed T9 land-pull-in-flight-landing: released, status draft → none, because offer 11738 of project unattended-nights: body read, no operator hold, no wait on the farm or a disabled tool; no overlap with a running or released task
- 12-25 20:24 board-write by ly:orch: changed T9 land-pull-in-flight-landing: body, because A second run halted the same way four minutes later
- 12-25 20:22 board-write by ly:triage: changed T9 land-pull-in-flight-landing: handle B1 → T9, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because Triage of note land-pull-in-flight-landing: a bug becomes a darn task, solid for the data risk in the pull rule; no other listed note shares its packages
- 12-25 20:21 board-write by ly:orch: created B1 land-pull-in-flight-landing (note), because Seen on auto-button-inherit on 2026-12-25; it stops runs that land close together

## pattern-shorten

- 12-26 10:14 settle by ly:RELAY: relayed ly:orch's answer to question #11747 to ly:pattern-shorten:describe, because the orch answered the forward of the question
- 12-26 10:14 settle by ly:RELAY: handed question #11747 on to ly:orch, because the answerer escalated: ly:pattern-shorten:describe asks to read the archived earlier description /home/knatte/Code/loomyard-LYMHUB/pattern-shorten/_lym/landing/summary-20261226T101313Z.md, to list each place text and code differed. The decision record and the board entry require that list ("The change description gives the total size before and after, the cap, and each place where text and code differed"), but neither allows a source outside the describe prompt's list. That prompt says "Read only these sources", though it also says a manual-check item an earlier description names may be dropped or rewritten. Allowing the read would grant what the entry and record do not state, and I am in doubt, so the orch decides. For the orch: allowing it, with each item checked against the current diff as the asker offers, looks low-risk. The archived file has a "## Where text and code differed" section (line 35). It may be stale: it predates at least one later change, since _lym/reviews/code/round-1-fixer-report.md line 28 adds a gap on PATTERN-daemon-wakeups.md to the unsettled differences in summary.md.
- 12-26 10:14 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-26 10:13 settle by ly:RELAY: started an answerer for question #11747 from ly:pattern-shorten:describe, because an answerer reads the run's records before its question reaches the orch
- 12-26 09:35 run-start by ly:DOBBY: started the run's first pass
- 12-26 09:35 board-write by ly:orch: changed T1 pattern-shorten: released, status draft → none, because the operator approved making and releasing it, 2026-12-26
- 12-26 09:35 board-write by ly:orch: created T1 pattern-shorten (task), because the operator ordered the task in chat on 2026-12-26

## tackler-empty-trace-markers

- 12-26 10:01 run-start by ly:DOBBY: started the run's first pass
- 12-26 09:48 board-write by ly:orch: changed T11 tackler-empty-trace-markers: released, status draft → none, because offer 11738 of project unattended-nights: body read, no operator hold, no wait on the farm or a disabled tool
- 12-26 09:48 board-write by ly:orch: changed T11 tackler-empty-trace-markers: depends_on, because offer 11738: overlaps the running groundwork-dossier in internal/battencli
- 12-25 20:22 board-write by ly:triage: changed T11 tackler-empty-trace-markers: handle B4 → T11, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because Triage of note tackler-empty-trace-markers: a bug becomes a darn task, light as an ordinary change; no other listed note shares its packages
- 12-25 20:21 board-write by ly:orch: created B4 tackler-empty-trace-markers (note), because Seen in the drive report of auto-button-inherit on 2026-12-25

## project-goal-and-budget

- 12-26 10:01 run-start by ly:DOBBY: started the run's first pass
- 12-26 09:14 board-write by ly:orch: changed T6 project-goal-and-budget: released, status draft → none, because The operator approved the task and its release on 2026-12-26
- 12-26 09:14 board-write by ly:orch: created T6 project-goal-and-budget (task), because Second of the five goal project tasks the operator approved on 2026-12-26; it waits on the first since both change internal/boardengine

## cherny-workflow-study

- 12-26 09:38 run-start by ly:DOBBY: started the run's first pass
- 12-26 09:38 board-write by ly:orch: changed T14 cherny-workflow-study: released, status draft → none, because the operator ordered this study to be done, 2026-12-26
- 12-26 09:37 board-write by ly:orch: created T14 cherny-workflow-study (task), because the operator ordered the study in chat on 2026-12-26

## energy-analyzer-study

- 12-26 09:37 run-start by ly:DOBBY: started the run's first pass
- 12-26 09:37 board-write by ly:orch: changed T13 energy-analyzer-study: released, status draft → none, because the operator ordered this study to be done, 2026-12-26
- 12-26 09:37 board-write by ly:orch: created T13 energy-analyzer-study (task), because the operator ordered the study in chat on 2026-12-26

## T1 research-raw-data-cleanup

- 12-26 09:33 board-write by operator: removed T1 research-raw-data-cleanup
- 12-26 09:07 run-start by ly:DOBBY: started the run's first pass
- 12-26 09:07 board-write by ly:triage: changed T1 research-raw-data-cleanup: released, status draft → none, because triage release of the darn task made from note research-raw-data-cleanup: no feature label, no operator hold
- 12-26 09:07 board-write by ly:triage: changed T1 research-raw-data-cleanup: handle E2 → T1, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because triage of note research-raw-data-cleanup: an enhancement note becomes a darn task; profile solid because it deletes many files and changes exception lists and a stencil
- 12-26 09:06 board-write by ly:orch: created E2 research-raw-data-cleanup (note), because The operator asked for an E note on 2026-12-26 after finding the old audit tables in a search

## B1 gate-go-module-no-package

- 12-26 09:14 board-write by ly:orch: removed B1 gate-go-module-no-package, because Done by 04f1541fb on main: a tier with targets runs nothing in a repository that holds no code of its language; not deployed yet
- 12-26 09:13 board-write by ly:orch: changed B1 gate-go-module-no-package: body, brief, because The operator said on 2026-12-26 that a repository with no code should have no gate
- 12-26 09:12 board-write by ly:orch: created B1 gate-go-module-no-package (note), because Reported by ten:orch on the word of the operator, 2026-12-26; a new goal project may start from such a repository

## F3 goal-driven-research-decisions

- 12-26 09:14 board-write by ly:orch: removed F3 goal-driven-research-decisions, because The project body and the five tasks of 2026-12-26 hold the settled design
- 12-26 09:08 board-write by ly:orch: changed F3 goal-driven-research-decisions: body, because The operator settled the names, the dossier and the interview additions on 2026-12-26; the open points are closed and the tasks are proposed
- 12-26 09:00 board-write by ly:orch: changed F3 goal-driven-research-decisions: body, because The operator likes the profile name feasibility; the note type name and the line to research are proposed
- 12-26 08:57 board-write by ly:orch: changed F3 goal-driven-research-decisions: body, because The operator decided on 2026-12-26 that the study is stored as its own note type, and suggested a darn profile of its own
- 12-26 08:54 board-write by ly:orch: changed F3 goal-driven-research-decisions: body, because the operator settled the order of research and interview, and said ok to the five proposals, in chat on 2026-12-26
- 12-26 08:48 board-write by ly:orch: changed F3 goal-driven-research-decisions: body, because the operator said on 2026-12-26 that a dedicated research agent is more thorough than the research of a Discussion, and that the interactive Discussion should serve as the interview
- 12-26 08:45 board-write by ly:orch: changed F3 goal-driven-research-decisions: body, because the operator decided in chat on 2026-12-26 that the judge files notes, not tasks
- 12-26 08:43 board-write by ly:orch: changed F3 goal-driven-research-decisions: body, brief, because the operator answered the study questions in chat on 2026-12-26

## F1 project-goal

- 12-26 09:14 board-write by ly:orch: removed F1 project-goal, because The project body and the five tasks of 2026-12-26 hold the settled design
- 12-25 18:41 board-write by ly:orch: changed F1 project-goal: status draft → none, because the operator ordered the study released now, and a note carries no draft status
- 12-25 18:41 board-write by ly:orch: changed F1 project-goal: body, handle T11 → F1, kind task → note, labels, project none → goal-driven-projects, because the operator wants this as a feature note in the project, to be planned later
- 12-25 18:41 board-write by ly:orch: changed T11 project-goal: depends_on, because the design is planned from the study
- 12-25 18:38 board-write by ly:orch: changed T11 project-goal: depends_on, because a goal project needs auto set for its own beam
- 12-25 18:36 board-write by ly:orch: changed T11 project-goal: body, because the operator settled where bugs go, what follows an empty project and that auto must hold for the project alone
- 12-25 18:32 board-write by ly:orch: created T11 project-goal (task), because operator 2026-12-25: draft it, so that it does not start by itself

## groundwork-dossier

- 12-26 09:14 run-start by ly:DOBBY: started the run's first pass
- 12-26 09:14 board-write by ly:orch: changed T4 groundwork-dossier: released, status draft → none, because The operator approved the task and its release on 2026-12-26
- 12-26 09:14 board-write by ly:orch: created T4 groundwork-dossier (task), because First of the five goal project tasks the operator approved on 2026-12-26

## T7 dotnet-all-targets-one-project

- 12-26 09:10 board-write by operator: removed T7 dotnet-all-targets-one-project
- 12-26 08:54 run-start by ly:DOBBY: started the run's first pass
- 12-25 20:40 board-write by ly:orch: changed T7 dotnet-all-targets-one-project: released, status draft → none, because Draft offer 59d736028901; read the body, no operator hold
- 12-25 20:40 board-write by ly:orch: changed T7 dotnet-all-targets-one-project: depends_on, because Draft offer 59d736028901: all three change internal/gatecli
- 12-25 20:29 board-write by ly:triage: changed T7 dotnet-all-targets-one-project: handle B1 → T7, kind note → task, profile none → solid, recipe none → darn, status none → draft, touches, because lone bug note dotnet-all-targets-one-project made a darn task by lym board entry-types; solid since a whole run split per project changes the green record

## T1 batch-gate-lock-file-halt

- 12-26 08:40 board-write by operator: removed T1 batch-gate-lock-file-halt
- 12-25 21:02 settle by ly:orch: hold lift, because The bench on Septim is in its last seconds and every CPU limit is undone
- 12-25 20:47 settle by ly:orch: hold: Farm bench of one CCD against the other on the operator's order; the orch lifts it when the bench ends, because The bench holds Septim to 16 CPUs, which slows this run's gates and can stop it on false CPU costs
- 12-25 20:47 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-25 20:40 run-start by ly:DOBBY: started the run's first pass
- 12-25 20:40 board-write by ly:orch: changed T1 batch-gate-lock-file-halt: released, status draft → none, because Draft offer 59d736028901; read the body, no operator hold
- 12-25 20:21 board-write by ly:triage: changed T1 batch-gate-lock-file-halt: handle B1 → T1, kind note → task, profile none → light, recipe none → darn, status none → draft, touches, because note batch-gate-lock-file-halt alone in internal/landingshed; bug type gives darn

## farm-gate-unrestored-local

- 12-26 08:35 settle by ly:RELAY: relayed ly:orch's answer to question #11716 to ly:farm-gate-unrestored-local:darn, because the orch answered the forward of the question
- 12-26 08:34 settle by ly:orch: decision add: No restore measurement in this run, because The farm server runs the installed lym, whose .NET row lacks the setting until this lands and is deployed, so the after figure cannot be taken here.
- 12-26 08:34 settle by ly:RELAY: handed question #11716 on to ly:orch, because the answerer escalated: The entry's fault 4 asks "Measure one restore before and after." and the decision record repeats that line in its Goal, with no Decisions or "Added after Discussion" entry that defers or drops it. Dropping the after figure, or moving it to after landing and deployment, is not a contradiction inside the record, so it does not follow from the entry and changes what the run delivers: a choice the record leaves open. It also turns on landing and deploying the change to the farm server, which lies outside this run. The asker reports that the before figure is in docs/research/csharp-farm-trial.md, that the farm server runs the installed lym without the setting, and that it plans no measurement calls; it proposes taking the after figure once the change is landed and deployed. If you accept that, record it on the run and decide who takes the after figure.
- 12-26 08:34 settle by ly:RELAY: mailed ly:orch the question item with its orch instruction, because the orch verdict of the item's kind
- 12-26 08:34 settle by ly:RELAY: mailed ly:orch the run-post item with its orch instruction, because the orch verdict of the item's kind
- 12-26 08:34 settle by ly:RELAY: batched the held-turn notice #11717 of ly:farm-gate-unrestored-local:darn, because an answerer works on its question #11716
- 12-26 08:33 settle by ly:RELAY: started an answerer for question #11716 from ly:farm-gate-unrestored-local:darn, because an answerer reads the run's records before its question reaches the orch
- 12-25 21:03 settle by ly:orch: hold lift, because The bench on Septim is in its last seconds and every CPU limit is undone
- 12-25 20:49 settle by ly:orch: hold: Farm bench of one CCD against the other on the operator's order; the orch lifts it when the bench ends, because The bench holds Septim to 16 CPUs, which slows this run's gates and can stop it on false CPU costs
- 12-25 20:49 settle by ly:RELAY: mailed ly:orch the run-watch item with its info instruction, because the info verdict of the item's kind
- 12-25 20:47 run-start by ly:DOBBY: started the run's first pass
- 12-25 20:40 board-write by ly:orch: changed T4 farm-gate-unrestored-local: released, status draft → none, because Draft offer 59d736028901; read the body, no operator hold
- 12-25 20:40 board-write by ly:orch: changed T4 farm-gate-unrestored-local: body, brief, depends_on, title, touches; merged T2 farm-nuget-audit-offline into farm-gate-unrestored-local, because Draft offer 59d736028901: the audit fix is one setting in the same area, too small for a run of its own
- 12-25 20:21 board-write by ly:triage: changed T4 farm-gate-unrestored-local: body, handle B2 → T4, kind note → task, labels, profile none → solid, recipe none → darn, status none → draft, title, touches; merged B3 dotnet-workload-check-local-gate into farm-gate-unrestored-local; merged B5 farm-build-errors-last-only into farm-gate-unrestored-local, because notes farm-gate-unrestored-local, dotnet-workload-check-local-gate and farm-build-errors-last-only bundled: their fixes share internal/gatecli (bundling rule); bug type gives darn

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

## F2 csharp-run-trial-decisions

- 12-25 19:27 board-write by ly:orch: removed F2 csharp-run-trial-decisions, because Its two faults are the tasks report-subdirectory-anchor and dotnet-gate-several-projects; gate.farm.peers is retired on main, so its third question falls away with the next deploy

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

## csharp-run-trial

- 12-25 18:21 run-start by ly:DOBBY: started the run's first pass
- 12-25 18:21 board-write by ly:orch: changed T6 csharp-run-trial: released, status draft → none, because operator 2026-12-25: do the rest, what needs no manual step of theirs
- 12-25 18:21 board-write by ly:orch: changed T6 csharp-run-trial: body, because operator 2026-12-25: do the rest, what needs no manual step of theirs

## Events with no entry

- 12-26 18:17 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-26 18:15 board-write by operator: changed T7 dev-build-spares-other-hubs: depends_on; removed T4 usage-drop-within-window; removed T5 dev-build-leaves-launchers
- 12-26 18:15 settle by ly:triage: the triage agent settled its line: tasks made: `trust-screen-enter-unchecked` (`trust-screen-enter-unchecked`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `trust-screen-enter-unchecked`, because Made the bug note trust-screen-enter-unchecked a darn task of profile light and released it, waiting on ask-state-outlives-dialog, whose touched path internal/shuttleengine overlaps it.
- 12-26 18:14 settle by ly:AUTONOMY: started the triage agent ly:triage over trust-screen-enter-unchecked, because the note-to-task row gives the module the line's notes
- 12-26 18:02 board-write by operator: changed T10 second-language-setup: depends_on; removed T6 gate-scope-per-language
- 12-26 17:49 board-write by operator: changed T11 risk-secret-content: depends_on; removed T8 risk-edit-after-vetting
- 12-26 17:32 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-26 17:31 board-write by operator: changed T13 ask-state-outlives-dialog: depends_on; removed T7 hub-languages-around-gate
- 12-26 17:13 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-26 17:11 board-write by operator: changed T12 risk-peer-key-files: depends_on; removed T9 farm-run-tier-language
- 12-26 17:05 board-write by operator: changed T8 risk-edit-after-vetting: depends_on; changed T11 risk-secret-content: depends_on; changed T12 risk-peer-key-files: depends_on; changed T13 ask-state-outlives-dialog: depends_on; removed T4 accepted-risks-on-page; removed T5 risk-unmarked-outside-text
- 12-26 16:49 settle by ly:triage: the triage agent settled its line: tasks made: `ask-state-outlives-dialog` (`ask-state-outlives-dialog`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: none, because Made the bug note ask-state-outlives-dialog a draft darn task, profile solid, touching internal/shuttleengine. Left it a draft with no waits, since it stays in the open project goal-driven-projects and the draft offer releases it with that project.
- 12-26 16:48 settle by ly:RELAY: dropped ly:snake-goal-trial:darn's reply #11963, because its forward has no entry in the relay record
- 12-26 16:48 settle by ly:AUTONOMY: started the triage agent ly:triage over ask-state-outlives-dialog, because the note-to-task row gives the module the line's notes
- 12-26 16:46 settle by ly:RELAY: dropped ly:snake-goal-trial:darn's reply #11945, because its forward has no entry in the relay record
- 12-26 16:35 board-write by operator: removed U5 accept-open-security-risks; removed U1 step-snake-goal-trial-q-f218c3f3
- 12-26 16:34 settle by ly:triage: the triage agent settled its line: tasks made: `risk-peer-key-files` (`risk-peer-key-files`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `risk-peer-key-files`, because Made the enhancement note risk-peer-key-files a darn task of profile solid (T12) and released it, waiting on accepted-risks-on-page, farm-run-tier-language (named by the line) and risk-secret-content (end of the docs/security.md chain).
- 12-26 16:33 settle by ly:AUTONOMY: started the triage agent ly:triage over risk-peer-key-files, because the note-to-task row gives the module the line's notes
- 12-26 16:33 settle by ly:triage: the triage agent settled its line: tasks made: `risk-unmarked-outside-text` (`risk-unmarked-outside-text`), `risk-edit-after-vetting` (`risk-edit-after-vetting`), `risk-secret-content` (`risk-secret-content`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `risk-unmarked-outside-text`, `risk-edit-after-vetting`, `risk-secret-content`, because E5, E6 and E7 touch different packages, so each became its own darn task of profile solid and was released; they are chained E5, E6, E7 after accepted-risks-on-page because all three change docs/security.md.
- 12-26 16:32 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-26 16:32 settle by ly:AUTONOMY: started the triage agent ly:triage over risk-unmarked-outside-text, risk-edit-after-vetting, risk-secret-content, because the note-to-task row gives the module the line's notes
- 12-26 16:31 settle by ly:RELAY: dropped ly:snake-goal-trial:darn's reply #11929, because its forward has no entry in the relay record
- 12-26 16:28 settle by ly:RELAY: dropped ly:snake-goal-trial:darn's reply #11917, because its forward has no entry in the relay record
- 12-26 16:19 board-write by operator: changed T6 gate-scope-per-language: depends_on; changed T7 hub-languages-around-gate: depends_on; changed T9 farm-run-tier-language: depends_on; removed T5 tier-names-its-language
- 12-26 15:54 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 15:54 board-write by operator: changed T9 farm-run-tier-language: depends_on; removed T2 farm-window-levels
- 12-26 15:32 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-26 15:24 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-26 15:24 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `step-snake-goal-trial-q-f218c3f3`; notes waiting: none; notes gone: none; tasks released: none, because The only listed note is of type user, which is never a task, and its step is the operator's to take, so I set a triage_skip on it and made no task.
- 12-26 15:23 settle by ly:AUTONOMY: started the triage agent ly:triage over step-snake-goal-trial-q-f218c3f3, because the note-to-task row gives the module the line's notes
- 12-26 15:22 board-write by operator: changed T5 tier-names-its-language: depends_on; removed T8 run-one-named-tier3-test
- 12-26 15:22 settle by ly:RELAY: dropped ly:snake-goal-trial:darn's reply #11869, because its forward has no entry in the relay record
- 12-26 15:04 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 15:03 board-write by operator: changed T8 run-one-named-tier3-test: depends_on; removed T4 gate-fixer-commit-unannounced; removed T1 chore-note-type
- 12-26 14:43 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 14:43 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 14:43 board-write by operator: changed T4 gate-fixer-commit-unannounced: depends_on; changed T8 run-one-named-tier3-test: depends_on; removed T2 farm-no-verdict-wait
- 12-26 14:25 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 14:25 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 13:59 board-write by operator: changed R1 farm-disk-measure: depends_on; changed T2 farm-no-verdict-wait: depends_on; changed T4 gate-fixer-commit-unannounced: depends_on; changed T8 run-one-named-tier3-test: depends_on; removed T1 farm-disk-storage
- 12-26 13:59 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 13:50 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-26 13:48 board-write by operator: removed T6 quarry-move-scratch-destination; removed T5 tackler-detached-chain-head; removed T7 sandbox-worktree-from-task
- 12-26 13:33 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 13:31 settle by ly:AUTONOMY: mailed ly:orch the triage item with its orch instruction, because the orch verdict of the item's row
- 12-26 13:31 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-26 13:28 settle by ly:AUTONOMY: started the triage agent ly:triage over farm-no-verdict-wait, cpu-budget-noise-halts-run, gate-fixer-commit-unannounced, cold-fixer-false-all-fixed, quarry-move-scratch-destination, tackler-detached-chain-head, run-one-named-tier3-test, budget-halt-reason-truncated, sandbox-worktree-from-task, report-gate-send-figures, vet-toolchain-crash-unseen, because the note-to-task row gives the module the line's notes
- 12-26 13:28 settle by ly:AUTONOMY: mailed ly:orch the intake item with its orch instruction, because the orch verdict of the item's row
- 12-26 13:16 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 13:16 board-write by operator: changed T4 describe-reads-earlier-text: depends_on; removed T2 wake-notice-flood
- 12-26 13:14 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-26 13:13 board-write by operator: removed T5 septim-six-gates; removed T8 goal-evaluation-followup-0364af
- 12-26 12:46 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 12:45 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 12:44 settle by ly:RELAY: dropped ly:septim-six-gates:darn's reply #11828, because its forward has no entry in the relay record
- 12-26 12:44 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 12:43 board-write by operator: changed T2 wake-notice-flood: depends_on; removed T7 landing-gate-fallback
- 12-26 12:41 settle by ly:RELAY: dropped ly:septim-six-gates:darn's reply #11821, because its forward has no entry in the relay record
- 12-26 12:39 board-write by operator: changed T2 wake-notice-flood: depends_on; changed T4 describe-reads-earlier-text: depends_on; changed T6 goal-project-sta-followup-808d44: depends_on; changed T7 landing-gate-fallback: depends_on; removed T12 goal-evaluation; removed T1 bisect-test-fixer-fake
- 12-26 12:36 settle by ly:triage: the triage agent settled its line: tasks made: `goal-evaluation-followup-0364af` (`goal-evaluation-followup-0364af`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: none, because Made the one enhancement note a draft darn task, profile solid, and left it a draft with no depends_on because it stays in project goal-driven-projects, which is not done, a beam or the bundled-fixes project; its body says goal-evaluation must land first, since that task makes the evaluation profile.
- 12-26 12:34 settle by ly:AUTONOMY: started the triage agent ly:triage over goal-evaluation-followup-0364af, because the note-to-task row gives the module the line's notes
- 12-26 12:31 settle by ly:RELAY: dropped ly:septim-six-gates:darn's reply #11809, because its forward has no entry in the relay record
- 12-26 12:31 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-26 12:20 settle by ly:RELAY: dropped ly:septim-six-gates:darn's reply #11802, because its forward has no entry in the relay record
- 12-26 12:14 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-26 12:12 board-write by operator: changed T1 bisect-test-fixer-fake: depends_on; removed T16 fixture-kill-wait-flake
- 12-26 12:11 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 12:11 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 12:11 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 12:11 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 12:11 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 12:11 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 12:11 settle by ly:RELAY: dropped ly:septim-six-gates:darn's reply #11784, because its forward has no entry in the relay record
- 12-26 12:08 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 11:51 board-write by operator: changed T12 goal-evaluation: depends_on; changed T16 fixture-kill-wait-flake: depends_on; changed T4 describe-reads-earlier-text: depends_on; changed T6 goal-project-sta-followup-808d44: depends_on; removed T7 goal-interview; removed T10 goal-project-start
- 12-26 11:34 settle by ly:triage: the triage agent settled its line: tasks made: `goal-project-sta-followup-808d44` (`goal-project-sta-followup-808d44`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: none, because Made the lone enhancement note a draft darn task (profile light) and left it unreleased with no depends_on, since it stays in the open project goal-driven-projects, which the triage rules leave to the draft offer; at release it should wait on goal-project-start (goalautonomy.go exists only on that branch), goal-evaluation and wake-notice-flood.
- 12-26 11:33 settle by ly:AUTONOMY: started the triage agent ly:triage over goal-project-sta-followup-808d44, because the note-to-task row gives the module the line's notes
- 12-26 11:31 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-26 11:12 board-write by operator: removed T17 bridge-first-send-flake; removed F1 changed-symbols-6b5229-decisions; removed T6 drop-changed-symbol-list
- 12-26 11:07 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-26 10:58 board-write by operator: changed T17 bridge-first-send-flake: depends_on; changed T1 bisect-test-fixer-fake: depends_on; removed T14 flaky-tests-weekly-2026w52
- 12-26 10:54 settle by ly:triage: the triage agent settled its line: tasks made: `describe-reads-earlier-text` (`describe-reads-earlier-text`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `describe-reads-earlier-text`, because Made the enhancement note describe-reads-earlier-text a light darn task (T4) and released it, waiting on goal-interview and goal-evaluation as the line named, and on wake-notice-flood, which shares the goal-evaluation wait and internal/landingshed.
- 12-26 10:53 settle by ly:AUTONOMY: started the triage agent ly:triage over describe-reads-earlier-text, because the note-to-task row gives the module the line's notes
- 12-26 10:51 board-write by operator: changed T2 wake-notice-flood: depends_on; changed T7 goal-interview: depends_on; changed T10 goal-project-start: depends_on; changed F1 changed-symbols-6b5229-decisions: depends_on; removed T6 project-goal-and-budget; removed T8 changed-symbols-review-check
- 12-26 10:46 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-26 10:45 board-write by operator: changed T12 goal-evaluation: depends_on; removed T13 darn-prompt-fitting-passages
- 12-26 10:43 settle by ly:triage: the triage agent settled its line: tasks made: `bisect-test-fixer-fake` (`bisect-test-fixer-fake`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `bisect-test-fixer-fake`, because Made the lone bug note bisect-test-fixer-fake a darn task with profile light, and released it waiting on flaky-tests-weekly-2026w52 and fixture-kill-wait-flake.
- 12-26 10:42 settle by ly:AUTONOMY: started the triage agent ly:triage over bisect-test-fixer-fake, because the note-to-task row gives the module the line's notes
- 12-26 10:37 board-write by operator: changed T11 pattern-code-disagreements: depends_on; removed T9 security-threat-model-page; removed T1 settle-eight-open-studies
- 12-26 10:34 board-write by operator: removed T15 docs-check-monthly-202612; removed U6 open-studies-choices-202612
- 12-26 10:34 settle by ly:triage: the triage agent settled its line: tasks made: `bridge-first-send-flake` (`bridge-first-send-flake`), `view-reexec-port-gap` (`view-reexec-port-gap`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `bridge-first-send-flake`, `view-reexec-port-gap`, because Both notes are bugs in separate packages, so each became its own darn task of profile light and was released; bridge-first-send-flake waits on flaky-tests-weekly-2026w52, which records no touches.
- 12-26 10:33 settle by ly:AUTONOMY: started the triage agent ly:triage over bridge-first-send-flake, view-reexec-port-gap, because the note-to-task row gives the module the line's notes
- 12-26 10:33 settle by ly:triage: the triage agent settled its line: tasks made: `fixture-kill-wait-flake` (`fixture-kill-wait-flake`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `fixture-kill-wait-flake`, because Made the lone bug note a light darn task (T16) and released it, waiting on goal-interview, the wait the line names, since that task touches internal/loomcli.
- 12-26 10:33 settle by ly:AUTONOMY: mailed ly:orch the triage item with its orch instruction, because the orch verdict of the item's row
- 12-26 10:32 settle by ly:AUTONOMY: started the triage agent ly:triage over fixture-kill-wait-flake, because the note-to-task row gives the module the line's notes
- 12-26 10:31 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-26 10:31 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-26 10:24 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `open-studies-choices-202612`; notes waiting: none; notes gone: none; tasks released: none, because The one listed note has type user, which is never a task, and it waits on the operator's answers, so I set a triage_skip on it and made no task.
- 12-26 10:24 settle by ly:AUTONOMY: started the triage agent ly:triage over open-studies-choices-202612, because the note-to-task row gives the module the line's notes
- 12-26 10:23 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `accept-open-security-risks`; notes waiting: none; notes gone: none; tasks released: none, because accept-open-security-risks is a user note, which is never a task and needs the operator's accept or refuse on each open risk, so I set a triage_skip on it and made no task.
- 12-26 10:23 settle by ly:AUTONOMY: started the triage agent ly:triage over accept-open-security-risks, because the note-to-task row gives the module the line's notes
- 12-26 10:18 board-write by operator: changed T9 security-threat-model-page: depends_on; removed F5 csharp-farm-trial-decisions; removed T11 tackler-empty-trace-markers; removed T1 pattern-shorten; removed U5 energy-analyzer-followup; removed U6 cherny-workflow-followup
- 12-26 10:17 board-write by operator: changed E4 open-studies-monthly: recur_filed; created T16 open-studies-monthly-202612 (task), because recurring note open-studies-monthly owes a task for the period at 2026-12-26T10:17:44Z
- 12-26 10:17 board-write by operator: changed E3 docs-check-monthly: recur_filed; created T15 docs-check-monthly-202612 (task), because recurring note docs-check-monthly owes a task for the period at 2026-12-26T10:17:44Z
- 12-26 10:17 board-write by operator: changed E2 flaky-tests-weekly: recur_filed; created T14 flaky-tests-weekly-2026w52 (task), because recurring note flaky-tests-weekly owes a task for the period at 2026-12-26T10:17:44Z
- 12-26 10:14 settle by ly:RELAY: dropped ly:pattern-shorten:describe's reply #11751, because its forward has no entry in the relay record
- 12-26 10:03 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-26 10:02 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 10:01 board-write by operator: changed T11 tackler-empty-trace-markers: depends_on; changed T2 wake-notice-flood: depends_on; changed T6 project-goal-and-budget: depends_on; removed T4 groundwork-dossier
- 12-26 09:49 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 09:45 board-write by operator: changed U6 cherny-workflow-followup: depends_on; changed F3 cherny-workflow-study-decisions: depends_on; removed T14 cherny-workflow-study
- 12-26 09:45 board-write by operator: changed U5 energy-analyzer-followup: depends_on; changed F1 energy-analyzer-study-decisions: depends_on; removed T13 energy-analyzer-study
- 12-26 09:40 settle by ly:RELAY: mailed ly:orch the notice item with its info instruction, because the info verdict of the item's kind
- 12-26 09:40 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `cherny-workflow-followup`; notes waiting: none; notes gone: none; tasks released: none, because cherny-workflow-followup is a user note, which is never a task, and it needs the operator's yes or no on each idea, so I set a triage_skip on it and made no task.
- 12-26 09:39 settle by ly:AUTONOMY: started the triage agent ly:triage over cherny-workflow-followup, because the note-to-task row gives the module the line's notes
- 12-26 09:39 settle by ly:triage: the triage agent settled its line: tasks made: none; notes skipped: `energy-analyzer-followup`; notes waiting: none; notes gone: none; tasks released: none, because U5 is a `user` note, which is never a task, and its step is the operator's yes or no on each study idea, so I set a `triage_skip` on it and made no task.
- 12-26 09:39 settle by ly:AUTONOMY: started the triage agent ly:triage over energy-analyzer-followup, because the note-to-task row gives the module the line's notes
- 12-26 09:30 settle by ly:RELAY: mailed ly:orch the report item with its info instruction, because the info verdict of the item's kind
- 12-26 09:13 settle by ly:AUTONOMY: mailed ly:orch the triage item with its orch instruction, because the orch verdict of the item's row
- 12-26 09:12 settle by ly:AUTONOMY: started the triage agent ly:triage over gate-go-module-no-package, because the note-to-task row gives the module the line's notes
- 12-26 09:07 settle by ly:triage: the triage agent settled its line: tasks made: `research-raw-data-cleanup` (`research-raw-data-cleanup`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: `research-raw-data-cleanup`, because Made the enhancement note research-raw-data-cleanup a darn task of profile solid (many files deleted, plus exception lists and a stencil), set its touches and no waits, and released it, since it carries no feature label and records no operator hold.
- 12-26 09:06 settle by ly:AUTONOMY: started the triage agent ly:triage over research-raw-data-cleanup, because the note-to-task row gives the module the line's notes
- 12-26 08:56 settle by ly:AUTONOMY: mailed ly:orch the tidy item with its orch instruction, because the orch verdict of the item's row
- 12-26 08:54 board-write by operator: changed T7 dotnet-all-targets-one-project: depends_on; removed T4 farm-gate-unrestored-local
- 12-26 08:35 settle by ly:triage: the triage agent settled its line: tasks made: `wake-notice-flood` (`wake-notice-flood`); notes skipped: none; notes waiting: none; notes gone: none; tasks released: none, because Made bug note wake-notice-flood a draft darn task (T2, profile solid for several bugs in one note), left a draft because it stays in project unattended-nights, which shows no beam; it touches internal/landingshed, as running task batch-gate-lock-file-halt does, so its release should wait on that one if still open.
- 12-26 08:35 settle by ly:RELAY: dropped ly:farm-gate-unrestored-local:darn's reply #11723, because its forward has no entry in the relay record
- 12-26 08:35 settle by ly:AUTONOMY: started the triage agent ly:triage over wake-notice-flood, because the note-to-task row gives the module the line's notes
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

