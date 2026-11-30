---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `plan-ahead-plan-inputs` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`:

- `circling`: the judge found no progress on recurring gating findings, or a design-wrong finding returned after a continue.
- `budget`: the budget is spent and the round cannot settle as an accept by itself:
  BLOCKING findings are still open, the round's live gate is red, or the soft-cap rule could not read its inputs.
  The detail below, when present, names which.
  A round whose review also holds `decision`-class findings reaches this cause when such BLOCKING findings are open,
  and its detail names those findings.
- `hard-cap`: the round is at or past the perch's hard cap with a design-wrong finding still open, or a continue was recorded there.
- `decision`: the round's review holds a finding the review cannot settle itself.
- `stalemate`: the review target stayed unchanged for the configured number of rounds in a row.

### Decision findings

Each finding below is a question the review could not settle itself.
Where an arbiter runs, it settles each finding the board entry and the decision record answer before the parent sees it.
Settle each remaining finding yourself when it is a run-level call, and put it to the operator only when it is a design question, unless a recorded operator decision answers it.

- `F4` (MEDIUM): A Rename pair whose Old side names a member a snapshot plan creates still fails the glyph resolve pass with blocking rename-old-unresolved: CanonicalizeHandles derives the new declaration from the Old side's found answer before the ahead exclusion runs, and D4 says such a ref passes the glyph resolve pass. Fix: Choose one. (a) Accept the gap: state in contracts/specs/loom-plan-checks-spec.md under the glyph-not-found entry, and in contracts/stencils/loom/loom-fragment-plan-ahead.md, that a Rename whose Old side a dependency's snapshot plan creates is not admitted while the record is unmerged, and that a card renames such a symbol only after the merge. (b) Build it: when plan.Ahead.Creates(oldRef) holds, have renameDeclSource derive the new declaration from the snapshot plan's own Create declaration for that member instead of from quarry, which needs the snapshot plans' declarations carried in planparser.AheadScope.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): Three new stops on an unreadable snapshot name no way forward and no test reaches them, against PATTERN-refusal-way-forward and the record's Constraints bullet naming an unreadable snapshot. Fix: In internal/loomshed/aheadscope.go, end each of the three errors with a trailing `way forward:` clause in the form contracts/specs/refusal-spec.md defines. The three errors are the plan-ahead record read in AheadSnapshotDirs ("read the plan-ahead record"), the snapshotSlugs listing error in AheadSnapshotDirs, and the non-not-exist os.ReadDir error in aheadScope ("list the snapshot plan in %s"). For the two snapshot-listing errors, name the same goto the parse error names: `lym loom goto --to Ahead-Check`, then `lym loom resume`; aheadCheck.startOver removes the snapshots and takes them again. For the record read, name the record's path, loomengine.PlanAheadRecordAt(anchorPath), and say to repair it so it parses before that goto, since startOver reads the same record first. Then add rows to TestValidatePlan_AheadSnapshotRead in internal/loomshed/aheadscope_test.go that reach each error without permkit and assert its way-forward text: a record file holding invalid JSON; a regular file at loomengine.AheadSnapshotsAt(anchorPath) in place of the directory; and a regular file at a snapshot's loomengine.AheadSnapshotPlanDir path. Unverified: that os.ReadDir on a regular file returns an error other than fs.ErrNotExist on every platform the gate runs on; on Linux it returns ENOTDIR.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the task's `beam.autonomy` is `full`, or cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so no decision enters the record, and `lym loom decision add` refuses.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
File every other call as a board note for a new task with `lym board upsert` and kind note.
Then record the segment's outcome with exactly one of:

- `lym loom circling continue plan-ahead-plan-inputs --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept plan-ahead-plan-inputs` to proceed

Then resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/plan-ahead-plan-inputs/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/plan-ahead-plan-inputs/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/plan-ahead-plan-inputs/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/plan-ahead-plan-inputs/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/plan-ahead-plan-inputs`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add plan-ahead-plan-inputs --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/plan-ahead-plan-inputs`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept plan-ahead-plan-inputs` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue plan-ahead-plan-inputs` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/plan-ahead-plan-inputs`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
