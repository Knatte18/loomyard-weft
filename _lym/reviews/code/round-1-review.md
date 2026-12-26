---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shedadapters/bouncerdecision.go#routeDecisions
    summary: "In a goal interview any decision-class or handed-over finding ends the review at once, past the checks every other decision accept faces, so open BLOCKING findings the fixer could still fix get no further round"
    fix: "In `routeDecisions`, act on `b.cfg.OperatorSettles` in two cases. (1) In `decisionRouteEscalate`, before `escalateUndecided` and only when `facts.escalated` is false: compute `refusal := b.decisionRefusal(round, verdict, ledger, CirclingAccept)`; when it is non-empty and `b.budgetReached(round)` is false, return `b.rejudge(ctx, round, verdict, refusal)` with handled true. Otherwise, when `verdict != verdictConverged`, `openBlockingKeysOf(ledger, burlerengine.ClassDecision)` is non-empty and `b.softCapWindowOpen(round)` is false, call `b.ensureFocus(round + 1)` and return `shedengine.Stuck, ptr, nil` with handled true, recording no escalation, as `holdAcceptOverOpenEntries` does outside the window. (2) In `decisionRouteAccept`, call `b.acceptRound(round, ptr)` in place of `settleDecisionAccept`, so that a resume over the accept `acceptForOperator` recorded settles as the first call would have. Every other round keeps passing as now. Add rows to the table in `internal/shedadapters/bouncer_escalation_test.go` that holds the two `OperatorSettles` rows: a CONTINUE below the budget with a decision finding and an open BLOCKING `scope` entry gives Stuck and records no accept. Update the `OperatorSettles` field comment in `bouncer.go`, the paragraph in `internal/shedadapters/doc.go` and the `operator_settles_setting` paragraph in `contracts/specs/shed-recipe-spec.md`, which say every escalation passes at once. Unverified: that the next round's reviewer always carries the unanswered decision finding forward, which I did not trace."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shedadapters/bouncercarryover.go#addDecisionAcceptFindings
    summary: "A design finding below BLOCKING that the fixer hands to the parent escalates the round, but when its ledger entry is LOW, NIT or closed the carry-over omits it, so in a goal interview nobody is ever told of it"
    fix: "In `addDecisionAcceptFindings`, when `b.cfg.OperatorSettles` is set, also add every finding of `reviewFindings` that is a key of `handedFindings(b.cfg.RunDir, round, reviewFindings)` and is not in `carried` yet, at any severity, with the same `CarryOverFinding` fields the BLOCKING loop sets. Leave the other rows' carry-over as it is, since a parent has read those findings in the escalation brief. Extend the function's docstring with the case, and add a row beside the two `OperatorSettles` rows in `internal/shedadapters/bouncer_escalation_test.go` with a LOW design finding whose fixer report gives the to-parent disposition, expecting its id in `wantCarried`. The fixture there writes no fixer report as far as I read it, so the row must write one."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/decision.go:1209
    summary: "The `lym loom decision store` refusal tells a goal interview standing at Goal-Approval to re-run the verb once the run is past Discussion-Bouncer, which it already is, so the caller gets the same refusal again"
    fix: "In the refusal at `decision.go:1209`, name both approval rows. Keep the Discussion-Review clause, and add that a run standing at Goal-Approval stores the record itself once the operator approves the goal in that session's pane, reached with `lym loom resume` when the run is halted. When `currentRow` equals `loomshed.NameGoalApproval`, give only that second way forward and leave out the closing `re-run this verb if` clause about Discussion-Bouncer. Keep `decision.go` within its limit in `cmd/lym/filelength_test.go`, 1886 lines."
  - id: F4
    severity: LOW
    class: design
    origin: handler
    location: internal/loomcli/goalapproval.go#recordGoalApproved
    summary: "The row takes any standing approval of the project as approval of the record, so after a withdrawn approval and a different goal approved with `lym board approve-goal`, a resume stores a record whose goal, checks or budget differ from the project's"
    fix: "In `recordGoalApproved`, after the slug and `GoalApproved` checks, parse the record with `boardengine.ParseGoal` and `boardengine.ParseGoalBudget` and the project's body with `boardengine.ParseGoal`. Return true only when the two goals are equal by `reflect.DeepEqual`, `project.Budget` is non-nil and `*project.Budget` equals the record's budget. A mismatch or a project body that does not parse returns false, nil, so the row halts and a resume opens the session, where `lym loom goal-approve` refuses with the withdraw command. Say so in the docstring. Add one row to `TestRecordGoalApproved` in `internal/loomcli/goalverbs_test.go` with another budget on the project. Unverified: whether that test's existing record and project fixtures state a parsable goal and budget; give them one if not."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/newestturn.go:53
    summary: "`ReadNewestTurn` reports an events file it cannot read as no running session, so the goal verbs tell the Goal-Approval session to run the verb itself, which it just did, and the read error is lost"
    fix: "In `ReadNewestTurn`, before the call to `runTurnStarts`, open `newest.EventsPath` for reading and close it again, and return `Turn{}, false, err` when the open fails. `callingTurn` in `internal/loomcli/goalverbs.go` already reports such an error through `rowVerbFailure`. Leave `runTurnStarts` as it is, since the instruction carry-over reads through it and treats an unreadable file as none."
  - id: F6
    severity: LOW
    class: scope
    origin: lens:code-correctness
    location: internal/shedrecipe/entries_bouncer.go:151
    summary: "The spec says a row with `operator_settles_setting` must carry `carry_over`, but nothing refuses a row without it, and such a row passes escalated rounds with every open finding dropped"
    fix: "In the Bouncer entry of `entries_bouncer.go`, after `operator_settles_setting` is read, refuse a row whose config sets `operator_settles_setting` while `carryOverSegment` is empty. Test the key's presence, not the setting's value, so the recipe fails whatever the setting holds. Name the row, both keys and the way forward: set `carry_over` to the row's segment, or drop `operator_settles_setting`. Add the case as a row to the table test that covers the Bouncer entry's other refusals."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/shed-recipe-spec.md:136
    summary: "The spec and the overview say a goal interview's review awaits no parent, but with `motif.discussion.review_ask_parent` on each Discussion-Review round still asks the parent orch and waits for the answer"
    fix: "In `shed-recipe-spec.md:136`, replace the claim that no round of the segment awaits the run's parent with one that no escalation of the segment does. In `docs/overview.md:2486`, replace `and awaits no parent` with wording that no escalation of it awaits the parent. The setting is off by default and asks for a second reader, so its behaviour stays as it is."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/wiring.go:961
    summary: "The comment on `ApproveDiscussion` still says the seam copies the record onto the board entry on Discussion-Bouncer's approved settle, which a goal interview now leaves to Goal-Approval"
    fix: "Extend the comment at `wiring.go:961` to say that a goal interview's record is not copied there, since the operator has yet to approve it. Join it into the existing lines so that `wiring.go` stays within its limit in `cmd/lym/filelength_test.go`, 1389 lines."
  - id: F9
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1863
    summary: "The overview says the `Motif` block runs the Discussion rows of `motif-recipe.yaml`, but the block now also holds Goal-Approval"
    fix: "At `docs/overview.md:1863`, say that the `Motif` block runs the rows of `motif-recipe.yaml`, without naming them as the Discussion rows."
---

# Review of the goal interview, round 1

The change builds each addition the record's `## Goal` lists, and I found no unrequested scope.
The weak part is the review before the approval: in a goal interview it can end earlier than the ordinary rules allow, and it can lose a finding on the way to the operator.
I ran no build, vet, lint or test.

### [MEDIUM] A decision finding ends a goal interview's review at once

**Location:** internal/shedadapters/bouncerdecision.go#routeDecisions
**Issue:** A decision accept normally goes through `settleDecisionAccept`.
Outside the soft-cap window, that function holds the accept and runs another round while a BLOCKING entry of another class is open, and it re-judges a round whose ledger drops a key.
With `OperatorSettles` set, `acceptForOperator` calls `acceptRound` directly.
Take round 1 with one LOW decision finding and one open BLOCKING design entry: the segment ends with its budget unspent, and the operator gets a defect the fixer could have fixed.
A dropped key passes too, and the carry-over reads only the current ledger and review, so that finding is lost.
A resume differs as well: if the call fails after the accept is recorded and before it is settled, the next call goes through `settleDecisionAccept`, which can hold or re-judge the same round.

### [MEDIUM] A handed-over design finding can vanish

**Location:** internal/shedadapters/bouncercarryover.go#addDecisionAcceptFindings
**Issue:** `parentFindings` counts a design finding the fixer handed over at any severity, so a LOW one escalates the round.
`carriesOver` drops LOW and NIT entries, and `addDecisionAcceptFindings` adds only decision-class and BLOCKING review findings.
On other rows the parent reads the finding and the fixer's reason in the brief.
In a goal interview no one is sent the brief, and the `OperatorSettles` comment itself says the operator learns of open findings only through the carry-over.
The record asks that what the review finds unclear goes to the operator.

### [MEDIUM] The `decision store` refusal loops at Goal-Approval

**Location:** internal/loomcli/decision.go:1209
**Issue:** `PastDiscussionApproval` counts Goal-Approval as not past the approval, so the verb refuses there.
The text then sends the caller to settle Discussion-Review and to re-run the verb once status shows the run past Discussion-Bouncer without a stored record.
A goal interview at Goal-Approval already matches that description.
Only the `lym loom resume` half of the text helps, and nothing names the session where the operator approves.

### [LOW] A different approved goal passes as approval of this record

**Location:** internal/loomcli/goalapproval.go#recordGoalApproved
**Issue:** The check compares the record's hash with the note, the project's slug, and whether the project holds any approval.
Suppose `lym loom goal-approve` succeeds and the row stops before it stores the record.
The operator then withdraws the approval, edits the project's goal and approves it with `lym board approve-goal`.
On resume the row reads the record as approved and stores it, although the project holds another goal.
The window is short, but the two then disagree with no warning.

### [LOW] An unreadable events file reads as no session

**Location:** internal/shuttleengine/newestturn.go:53
**Issue:** `runTurnStarts` returns nothing when the events file cannot be read, and `ReadNewestTurn` turns that into "not found" with no error.
The verbs then answer that the caller is no running session of the run, with a way forward the session has already followed.

### [LOW] A row may settle for the operator with no carry-over

**Location:** internal/shedrecipe/entries_bouncer.go:151
**Issue:** `writeCarryOver` returns without an error when the seam is nil, so an escalated round passes and its open findings are recorded only in the run directory.
The spec states the requirement, but neither the entry nor `NewBouncer` checks it.
The shipped recipe sets both keys, so only a later recipe is exposed.

### [LOW] The docs overstate that no parent is awaited

**Location:** contracts/specs/shed-recipe-spec.md:136
**Issue:** `discussionParentSeat` reads `motif.discussion.review_ask_parent` alone, and nothing turns it off for a goal interview.
With that key on, a round asks the parent and waits up to its cap.

### [NIT] The `ApproveDiscussion` comment is out of date

**Location:** internal/loomcli/wiring.go:961
**Issue:** The seam now calls `approveReviewedDiscussion`, which stores nothing for a goal interview.
The comment describes the copy as unconditional.

### [NIT] The overview names only the Discussion rows

**Location:** docs/overview.md:1863
**Issue:** `motif-recipe.yaml` now ends with Goal-Approval, which is no Discussion row.

## Focus verdicts

1. **Operator-only approval: not a defect.**
   I found no path that puts the bare phrase into the pane without the operator typing it.
   A creel text inject carries a `[creel] inject` prefix; only a bare slash command goes without one.
   Verified sends, such as gate re-prompts and hold reminders, are recorded as sent texts and excluded.
   Hook mail is no prompt text, and a carried instruction sits inside the new run's prompt.
   `Turn.Position` is an offset in the run's events file, which a relaunch keeps.
   A new run gets a new file, and `prepareGoalApproval` removes the old proposal before it starts.
2. **Record versus project: one gap, F4.**
   A failed note write, a repeat call, a failed store, an edited record and a withdrawn approval each have a way forward that works.
3. **`goal_interview` read twice: not a defect.**
   Both reads go through the same config layers of the worktree, and the sampler wrapper changes only `sampler.land`.
   A recipe with no Discussion-Write record skips the goal-form check.
   A tapestry whose Motif block runs a goal interview goes on to Arras after the approval. The docs offer the setting for a motif task only, and I ran no such recipe.
4. **`operator_settles_setting`: F1, F2 and F6.**
   Every escalation goes through `escalateRecording`, so none awaits the parent.
   An unreadable escalation record still halts, which is right.
   The moved escalation code is unchanged for rows without the setting.
5. **Callers of the approval row: F3, F8 and F9.**
   The interrupt policy, record ownership, timing spans, runs view and role docs are covered.
6. **Goal form and layout: not a defect.**
   The discussion check has never checked section order, so it accepts Checks and Budget in the spec's order and enforces no order for any record.
   `ParseGoalBudget` and `setBodySection` handle fences, repeated headings and existing body text as their comments say, and `withGoalOf` reads the result back.
7. **Scope: each listed addition is built**, subject to F1 and F2.
   The stencils' phrase and verb names match the code.

## Rejected

- Lens code-correctness 3, the operator check fails open when the sent-texts file cannot be written: it also needs a lym send of the bare phrase, and I found no caller that makes one.
- Lens code-correctness 4, turning `goal_interview` off between the review and Goal-Approval leaves the record unstored: every entry gate reads the setting as it stands when the run reaches the row, and changing it mid-run is a deliberate act.
- Lens code-correctness 5, a phrase queued before the proposal counts as typed after it: it rests on how the provider queues input, which neither the lens nor I confirmed.
- Lens code-scope 1, `review_ask_parent` as a MEDIUM scope gap: the key is off by default and asks for a second reader, so only the docs are wrong. Kept as F7.
- Lens code-scope 2: the same defect as F2.
- Lens code-scope 3, the open points go to a new session: the operator answers in the run's own window, and the session reads the record and the interview's log first. The record's words are "in the same pane", and I did not check whether the tmux pane itself is reused.
- `motif.discussion.goal_interview` classified as `CategoryNone`: the key moves the approval to the operator rather than switching it off, and a task's run settings land in the pair's local layer, which refuses a guard key.
- Lower limits in `cmd/lym/filelength_test.go`: the limits went down, so no check was loosened and no trailer is due.
