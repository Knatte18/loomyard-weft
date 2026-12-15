---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `intake-outsider-before-board` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`:

- `circling`: the judge found no progress on recurring gating findings, or a design-wrong finding returned after a continue.
- `budget`: the budget is spent and the round cannot settle as an accept by itself:
  BLOCKING findings are still open, the round's live gate is red, or the soft-cap rule could not read its inputs.
  The detail below, when present, names which.
  A round whose review also holds `decision`-class findings reaches this cause when such BLOCKING findings are open,
  and its detail names those findings.
- `hard-cap`: the round is at or past the perch's hard cap with a design-wrong finding still open, or a continue was recorded there.
- `decision`: the round's review holds a finding the review cannot settle itself.
- `stalemate`: the review target stayed unchanged for the configured number of rounds in a row,
  or the fixer deferred a carried finding in this round and the round before, so another round would defer it again.
  The detail below, when present, names each such finding and the fixer's reason.

### Decision findings

Each finding below is a question the review could not settle itself.
Where an arbiter runs, it settles each finding the board entry and the decision record answer before the parent sees it.
Settle each remaining finding yourself when it is a run-level call, and put it to the operator only when it is a design question, unless a recorded operator decision answers it.

- `F3` (MEDIUM): "vetted":true vouches for whatever the import's own fresh read finds, so an outsider's comment added after the operator read the issue lands unvetted in an ordinary note that triage may turn into a task, with no mark left to stop it. Fix: A choice for the run's parent, since the change description accepts this gap and the board entry asks that only vetted text reach the board. Either accept the gap as described, or bind the vetting to what was read: let the import payload carry the number of comments the operator vetted, and have `intakeImport` refuse when the fresh read's `len(read.Comments)` differs, naming the new comments as the way forward. The second choice leaves an edit of the issue body or of an existing comment unseen, since `hubissues.Issue` and `hubissues.IssueComment` carry no update time.
- `F6` (LOW): An entry an older build marked outsider_text stays skipped by triage and the sweep, and a vetted import of its issue reports success as already recorded while the mark stays, so the goal that no entry is silently skipped holds for new imports only. Fix: A choice for the run's parent. Either accept the gap for older entries, which the change description discloses, or build a way to clear the mark. A clear in `importIssue` alone does not hold: internal/boardengine/replay.go merges the mark as sticky, so a replay onto origin's marked entry sets it again, and an entry merged from several issues would need each one vetted. This hub's live board holds two marked entries, both tasks in a run and no note.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The new operator-only step, vetting an outsider's issue, has no row in the settlement table, and the role text states the levels it holds at, which PATTERN-autonomy-table forbids; at full the table's orch-choice row gives the orch the step the text denies it. Fix: 1) In internal/stopclass/actions.go add a constant `ActionVetIssue Action = "vet-issue"` with a doc comment beside `ActionIntakeByOrch`, list it in `actionOrder` directly after `ActionIntakeByOrch`, and add its `actionTable` row: text "vet an issue an account other than the hub's own wrote to, which lets intake import it", off, halts, full and unread all `VerdictOperator`, `noOverride: true`, `enforcedBy: enforcedByRoleIntake` (the `ActionFeatureNote` row is the precedent). 2) In internal/stopclass/stopclass_test.go add the row `{stopclass.ActionVetIssue, operator, operator, operator, operator, closedCells, false}` after the `ActionIntakeByOrch` row. 3) In docs/overview.md add the rendered row after `intake-by-orch`, as `stopclass.RenderActions` prints it, so `TestOverviewAutonomyTable_MatchesTheRenderer` passes. 4) In contracts/orchrole/role-intake.md drop "at every autonomy level" and have the waiting-issue bullet say that vetting is the `vet-issue` row's step in `lym beam autonomy`; keep that the orch tells the operator the number and imports with `"vetted":true` once the operator says it is vetted. 5) Name the `vet-issue` row the same way in plugins/ly/skills/board/SKILL.md's waiting-issue bullet and in contracts/stencils/autonomy/autonomy-kind-intake.md.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add intake-outsider-before-board --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule intake-outsider-before-board --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue intake-outsider-before-board --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept intake-outsider-before-board` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/intake-outsider-before-board/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/intake-outsider-before-board/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/intake-outsider-before-board/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/intake-outsider-before-board/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/intake-outsider-before-board`.

## What to do

Settle the question only when a recorded operator decision answers the envelope's question directly.
A recorded operator decision is one of:

- A passage of the task's board entry that the entry marks as an operator decision with a date, as `Operator decision (<date>)` does.
- A board note whose body states that it records an operator decision.
- A decision-record entry added with `--by operator` that is already in the committed decision record when the escalation arrives.
- A Discussion answer that the support log's `## Interview` shows the operator gave.

These never count: an `Idea` or agent-suggestion passage, an operator view not marked as a decision, a decision-record entry added with `--by arbiter` or `--by parent`, a writer's auto-pick, and an `## Auto-mode assumptions` entry.
`--by` is an unverified label, since only `--by arbiter` is restricted, so a `--by operator` entry counts only when it was in the committed decision record before the escalation.
Never settle a question whose answer widens the task's scope, and never accept over an open design-wrong finding unless a recorded operator decision covers that finding.
At cause `budget`, decide nothing: report back to your parent session what the cause names,
which the parent settles by accepting the round or ordering another one.

When a recorded operator decision answers the question:

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add intake-outsider-before-board --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/intake-outsider-before-board`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept intake-outsider-before-board` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue intake-outsider-before-board` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/intake-outsider-before-board`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
