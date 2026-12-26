```yaml
lens: code-correctness
outcome: reported
```

Task: run every function, branch and error path the diff adds or changes with concrete inputs (lens `code-correctness`).

## Cases run

**`boardengine/goalinterview.go`**
- `ParseGoalBudget`: correct for all cases. A missing heading, `- hours: 0`, a limit given twice, a missing limit and blank lines give a refusal or the right value. `- hours: 999999999` parses.
- `ApproveInterviewedGoal`: correct.
  - An unparsable goal or budget is refused before any write.
  - A repeat with the same goal and budget is a no-op, and another approved goal is refused with the withdraw command.
  - A done project, an unknown slug and an entry that is no project are refused.
  - The write runs as a copy with an empty strand name, so `checkGoalChanges` passes it and the caller's board stays unchanged.
- `withGoalOf`: correct. A project body with `## Goal` twice, or with an unclosed fence, is refused by the read-back.
- `setBodySection`: correct for an empty body, an absent heading, the heading last, the heading first with text after it, a fenced `## Goal`, CRLF lines and a last line with no newline.

**`loomcli`**
- `readGoalNote`, `writeGoalNote`, `recordHash`: correct for an absent, malformed and unwritable file.
- `goalProposeVerb`: correct for the wrong row, an absent record, findings, a failed turn read and a failed note write. A record edited between the read and the check gets the older hash, so approval is refused.
- `callingTurn`: wrong refusal text when the events file cannot be read (finding 6).
- `goalApproveVerb`:
  - Correct for no proposal, a changed record, the same turn, other text and a failed project lookup.
  - When the board write succeeds and the note write fails, a re-run in the same turn completes.
  - A phrase queued before the proposal is accepted (finding 5).
- `recordGoalApproved`: correct for an absent note, another hash, a withdrawn approval, a moved task and a failed board read.
- `prepareGoalApproval`: correct for an absent proposal, a failed remove and a failed notice.
- `approveReviewedDiscussion`: correct for both values. The record is lost if the setting changes later (finding 4).
- `goalInterviewSeam`: correct for a read error, nil, a string and both bools.
- `goalProject`: correct for a task not on the board, one with no project and a dangling project.
- `withDiscussionDirectives`: correct for the setting off, no project, a goal already approved and a stencil read failure.
- `refuseAwayFrom`, `rowVerbFailure`, `currentRunRow`, `refuseOutsideRaddleWrite`: correct. The raddle texts and results are as before.
- `runningRecordOwner`, `sessionReaderOf`, `liveRunStrands`, `discussionCheck`: correct. `commitDiscussion` and `discussionCommitPathspec` moved unchanged.

**`loomengine`, `loomrecipe`, `loomshed`, `shedrecipe`, the rest**
- `DiscussionTable` guard, `GoalApprovalTable`, `GoalInterviewDirective`: correct, bad model-spec and unreadable stencil included.
- `PastDiscussionApproval`: correct for an empty row, the goal row, a row after it and a recipe without it.
- `goalFormFindings`, `ValidateDiscussion`: correct for a nil seam, off, a seam error, both parts bad and an absent record.
- `goalApproval.Call`: correct for a cancelled context, an approval that already stands, a Stuck session, a record changed after approval, and errors from `Approved` and `Settle`. A repeat converges.
- `goalApprovalEntry`, the `bouncerEntry` key, `OwnsDecisionRecord`, `verbRefusals`, `tapestryPhaseTable`: correct.

**`shuttleengine/newestturn.go`**
- `ReadNewestTurn`: correct for no root, no run and an unknown engine. An unreadable events file reads as "no session" (finding 6). A failed sent-text write or read fails open (finding 3).

**`shedadapters/bouncerescalate.go`**
- The moved functions are unchanged with `OperatorSettles` off.
- `acceptForOperator`: correct for causes circling, stalemate, budget and hard cap, and for a failed decision write. Wrong for cause decision (findings 1 and 2).

## Findings

**1. MEDIUM, design, `internal/shedadapters/bouncerescalate.go:76-90`**

A goal interview's decision escalation passes the round without the checks every other decision accept faces.

- **Check skipped:** a recorded accept goes through `settleDecisionAccept`. It re-judges on a refusal, and holds the accept while an open BLOCKING entry of another class stands on an unconverged round. `acceptForOperator` calls `acceptRound` directly.
- **Case A:** round 1 is CONTINUE with one LOW decision finding and an open BLOCKING design entry. The segment ends at once with its budget unspent. Under the normal rule, that accept starts another fix round.
- **Case B:** round 2's ledger drops an open BLOCKING key from round 1, and the review holds one decision finding. The round passes. The carry-over is built from round 2's ledger and review only, so the dropped finding never reaches the operator. The normal path refuses this with `the ledger drops key`.
- **Resume differs:** if `beginSettle` fails, or the driver dies after the decision file is written and before the settle record, the next call takes `settleDecisionAccept`. The same round then holds, re-judges or halts with `decision halt: `.
- **Evidence:** `bouncerdecision.go:226`, `:264-291`; `bouncerdecisionrules.go:113-129`; `bouncer.go:1106-1129`; `bouncercarryover.go:59-79`.

**2. MEDIUM, design, `internal/shedadapters/bouncerescalate.go:81-90` with `bouncercarryover.go:59-79`**

A LOW design finding the fixer handed to the parent escalates the round and then disappears.

- **Case:** the review holds one LOW design finding, and the fixer hands it over. `parentFindings` counts it, so the round escalates and passes.
- **Loss:** `carriesOver` drops LOW entries, and `addDecisionAcceptFindings` adds only decision-class and BLOCKING review findings. The carry-over has no entry for it.
- **Effect:** with a parent, the brief showed the finding and the fixer's reason. Here nobody reads the brief, while the new field comment says "What the round leaves open reaches the operator only through CarryOver." A handed MEDIUM finding is carried, but without the fixer's reason.
- **Evidence:** `bouncerdecision.go:68-81`, `:364-370`; `bouncercarryover.go:123-154`, `:160-165`.

**3. LOW, design, `internal/shuttleengine/newestturn.go:53-58`**

The operator check fails open when the sent-texts file cannot be written or read.

- **Case:** another session sends `approve goal` into the run and `recordSentText` fails to write. The failure is only logged. `sentTexts` then lacks the text, and the send reads as `OperatorText`, so `goal-approve` accepts it.
- **Read failure:** an unreadable file has the same effect, since `sentTexts` returns an empty set.
- **Why it matters now:** the old cost was a wrongly carried instruction. `ReadNewestTurn` makes it an approval and returns no error.
- **Evidence:** `carryover.go:22-36`, `:38-56`, `:95`.

**4. LOW, design, `internal/loomcli/goalapproval.go:83-88`**

Turning `goal_interview` off after the Bouncer has settled ends the run with its record stored nowhere on the board.

- **Case:** the Bouncer settles with the setting on, so `approveReviewedDiscussion` stores nothing. The setting is turned off before Goal-Approval runs. That row's entry gate then skips it, and a lone motif run ends Done.
- **Effect:** no error is given, and the reviewed record is missing from the entry.
- **Evidence:** `contracts/recipes/motif-recipe.yaml`, the `entry_gate` and `approve_seam` keys.

**5. LOW, design, `internal/loomcli/goalverbs.go:178`**

An approval typed before the record was shown can count as typed after it.

- **Case:** the operator types `approve goal` while the session is still working, before `goal-propose` runs. If the provider queues the message, its turn starts after the proposal, so `turn.Position > proposal.Turn` holds.
- **Contradiction:** the doc comment says the verb takes only an approval typed "after that same record was put to them". The check compares when the turn started, not when the text was typed.
- **Not confirmed:** I inferred the queueing and did not read provider code for it.
- **Evidence:** `newestturn.go:57-58`, `goalverbs.go:178`.

**6. LOW, design, `internal/shuttleengine/newestturn.go:53-56`**

An events file that cannot be read is reported as "the caller is no running session of this run".

- **Case:** the run record reads as running, but `os.ReadFile(rs.EventsPath)` fails. `runTurnStarts` returns nil, and `ReadNewestTurn` returns false with no error.
- **Effect:** the Goal-Approval session is told to run the verb itself, which it just did. The read error is lost.
- **Evidence:** `carryover.go:79-82`, `goalverbs.go:142-145`.

**7. LOW, design, `internal/shedadapters/bouncer.go:176-180`**

`OperatorSettles` without a `CarryOver` seam is accepted and drops every open finding.

- **Case:** a recipe row sets `operator_settles_setting` and no `carry_over`. `writeCarryOver` returns nil, and the round passes with nothing recorded.
- **Contradiction:** the field comment says the segment "needs that seam", but neither `NewBouncer` nor `bouncerEntry` refuses its absence. The shipped motif recipe sets both, so this affects only a later recipe.
- **Evidence:** `bouncer.go:299-350`, `bouncercarryover.go:23-26`.

## Tool calls (5; no throwaway repository created)

1. Bash: the non-test Go diff and six whole files. My context held only a summary of them after compaction.
2. Read: the saved output of call 1, which was cut to a preview.
3. Bash: `runTurnStarts`, the fence reader, the decision-accept rules and the circling-decision writers. The summary lacked their code.
4. Bash: `multillm.go`, for the order of probe, prepare and archive. The summary lacked its code.
5. Bash: `sentTexts`, turn positions, `CreatedAt`, `liveSettleRecord`, `boolSetting` and the motif recipe. The summary lacked their code. A search for `internal/claudeengine` in the same call found no such directory.
