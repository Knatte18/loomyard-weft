---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `empty-diff-run-loses-report` has stopped at round 1 and is `awaiting` a decision.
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

- `F3` (MEDIUM): The board entry's point that a bench or study run's report should land as a file is built by no change; the change description defers to darn.report_dir's passage, but the docs profile the reported run used sets no report_dir, so that passage never reaches such a run. Fix: The run's parent chooses: accept the gap and leave the point for a board note, or build it, for example by giving the docs profile's darn row a report_dir in internal/runprofile/template.yaml (and the same default in internal/configsync/testdata where it mirrors the template), so a docs-profile darn run is told to commit its report as a file. Either way, correct the change description's Design decisions bullet, which implies the existing passage covers the reported case.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The Finalize copy rests on a false premise: the darn writer's commit decorator already commits _lym/landing/summary.md into the run's records, and its archive tag carries it, so the kept description.md duplicates a tracked record, commit eff0c482's Root-Cause trailer names a defect that does not exist, and the notice points the orch at the duplicate without naming how to read it once the worktree is gone. Fix: Drop the copy. Remove keepDescription and the landingrecord.go header line about it; in internal/landingshed/finalize.go#recordLanding restore the early-return condition to RecordLanding == nil && RecordLandedSize == nil and drop the keepDescription call (keep emptyDiff computed once); remove the added KeptDir doc line in internal/landingshed/deps.go, the added lines in internal/lymdirs/dirs.go KeptDirName and the internal/shedrun/kept.go header, and keptDescriptionFileName, KeptDescriptionRel and KeepDescription from internal/shedrun/kept.go (and its path import if unused); drop the kept-description assertions, the KeptDir assignment, the added doc line and the io/fs import from TestFinalize_RecordsWhetherTheLandedDiffIsEmpty. Make the notice name the description the writer already committed: in internal/battencli/dobbyreads.go set the RunView field from the landing directory's summary path, filepath.ToSlash(filepath.Join(loomengine.LandingDirRel(), summaryparser.FileName)) (unverified: battencli imports neither loomengine nor summaryparser today, so the fixer checks no import cycle results), rename the field and its doc in internal/dobbyengine/passes.go to say it is the run's committed change description, and in landNoticeLine word the suffix as '; its change description is in the run's records as <path>; lym report landed --slug <slug> --extract <dir> restores it'. Update the two TestLandNotices rows' expected line and fixture value to match. Rewrite _lym/landing/summary.md so it no longer claims the description stayed only in the records worktree, and land the change in a new commit whose Root-Cause trailer names the real defect: the empty landing went unreported unless beam.land_notice read on, and nothing told the orch where the committed description lives. If the fixer keeps the copy instead, PATTERN-run-records.md's kept-records list and loomcli/landingindexrow.go#keptRecordPaths must name it, and the Merge danger blast radius must cover the landing.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add empty-diff-run-loses-report --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule empty-diff-run-loses-report --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue empty-diff-run-loses-report --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept empty-diff-run-loses-report` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/empty-diff-run-loses-report/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/empty-diff-run-loses-report/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/empty-diff-run-loses-report/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/empty-diff-run-loses-report/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/empty-diff-run-loses-report`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add empty-diff-run-loses-report --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/empty-diff-run-loses-report`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept empty-diff-run-loses-report` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue empty-diff-run-loses-report` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/empty-diff-run-loses-report`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
