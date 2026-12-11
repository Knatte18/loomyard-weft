---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `board-note-slug-path-escape` has stopped at round 1 and is `awaiting` a decision.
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

- `F3` (MEDIUM): The record's fix for the replay asks to run the write rules the doc names on each replayed change; the diff instead runs the slug and project removal rules only and rewrites the replay docs to say the promotion, park, task-creation and raddle store rules run only on a direct write, a narrowing no ruling records. Fix: This needs the run parent's ruling, since the record's Rulings section is empty. Choice one: accept the narrowing as the diff documents it (replay.go header lines 6-8, doc.go lines 543-546, and the reason in _lym/landing/summary.md Design decisions). Choice two: run the remaining rules in replay too, checkDiscussedPromotion, checkNewSlugs with the pair slug rule for added tasks and projects, checkParkChanges and checkTaskCreation, judged against origin's entries, and restore the doc line that every replayed change passes the board's own write checks.
- `F7` (LOW): A render that fails at the disk after the save, such as a full disk in RenderToDisk's WriteFile, is still reported as a failed write although board.json and the decision records changed, the record's harm for bug 2; the diff checks only the in-memory render before the save, and only the change description names the gap. Fix: This needs the run parent's ruling. Choice one: accept the gap as _lym/landing/summary.md Design decisions names it. Choice two: take the record's other option for the post-save render too, returning the saved write's result with a render warning instead of an error from boardCriticalSectionRollingBack when RenderToDisk fails after the save.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The change fixes five faults the bug-hunt-fabric study filed, yet leaves the study's preamble outcome and its index entry saying nothing has acted on the study, against PATTERN-research-preamble. Fix: In docs/research/bug-hunt-fabric.md, keep `status: open` and replace the outcome text with one that opens `open;` and names the five fixed faults by their slugs from the report's own table (board-note-slug-path-escape, board-write-error-after-save, board-replay-skips-write-checks, boardserve-refuses-landed-write, boardserve-exit-skips-drain), saying the other filed faults stay open. In docs/research/README.md:60, replace `Outcome: open; nothing has yet acted on the study.` with the same outcome text. Leave the rest of the report as it is. cmd/lym/researchpreamble_test.go checks that the two outcomes agree with the status.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add board-note-slug-path-escape --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule board-note-slug-path-escape --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue board-note-slug-path-escape --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept board-note-slug-path-escape` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/board-note-slug-path-escape/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/board-note-slug-path-escape/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/board-note-slug-path-escape/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/board-note-slug-path-escape/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/board-note-slug-path-escape`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add board-note-slug-path-escape --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/board-note-slug-path-escape`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept board-note-slug-path-escape` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue board-note-slug-path-escape` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/board-note-slug-path-escape`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
