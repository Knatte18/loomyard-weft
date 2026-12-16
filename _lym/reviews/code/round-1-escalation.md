---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `review-branch-own-session` has stopped at round 1 and is `awaiting` a decision.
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

- `F13` (MEDIUM): A review pair the old verb made carries no mark, so after the upgrade the dobby removes it as an ordinary orphan while its pull request is open, pushing its records branch under the author's name Fix: Two choices. Accept the manual step in the change description's Merge danger section, and correct it there: besides archiving the tips, the ordinary removal pushes the records branch under the author's name, which the deleted prreview doc gave as the reason for a local removal. Or have IsReview also answer true for a slug the old record .lym/review-pair/pairs.json names, until no such pair stands, against the repository's rule of no compatibility shims.
- `F14` (MEDIUM): A review halted or stopped at any row keeps its pair after the branch and the pull request are gone, though the entry says the dobby tears it down once neither holds Fix: Two choices. Accept the gap the change description names, that a halted review's pair stays until the run is resumed or cancelled, and have the parent rule on it. Or build it: give the run view a fact that a review's subject is gone, read through reviewtask.TaskStands at the leftover teardown's backoff, and let leftoverKind return a kind for a halted review with it, torn down locally as a landed review is.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): Re-making a gone review pair passes no OriginBranch, so it can adopt the author's own branches from origin with no review mark and then push to them Fix: In hubReadoptSeams' Add, read reviewedBranch(location, slug) and pass it as AddOptions.OriginBranch beside AdoptLocal and AdoptOnly. In internal/fabricengine/add.go readBranches, let a set OriginBranch win over the AdoptOnly lookup through PairTaskBranchOrOrigin, so codeBranch is the reviewed branch and the records probe takes the short-circuit that never reads the author's records. A pair whose local records branch is gone is then refused as ErrNotLive instead of adopting the author's, and one that still has it keeps or regains the mark, since addOriginRecord ors in FromOrigin. Add one flow to the fabricengine test TestAdd_WiresAPairAndRollsBackAFailedOne: an adopt-only add over a named branch with no local records, where origin holds the author's records, is refused with nothing made. Unverified: how fabriccore.JudgeWarpLeftover answers a local review branch that is ahead of origin under fromOrigin with a live records branch, and the way forward failReadopt words for ErrNotLive on a review; read both before the edit.
- `F2` (BLOCKING): Once a finished review's pair and board entry are both gone, IsReview reads false and the dobby's done-run clear archives and deletes the author's branch on origin Fix: Make the run's own records say it is a review. In internal/shedrun, beside WriteChildRecipe and ReadChildRecipe, add a writer and a reader of a small review record in batten's run directory on the prime. Write it in CreateWorktree in internal/battencli/wire.go once reviewedBranch returned a branch and before top.Add. In pairteardown.IsReview read it as a third source, after the pair's origin record and the board entry. discardTaskBranchIfPresent, hubCancelDeps and PairStands then answer right while the run directory stands, and ClearDoneRun calls the discard before it removes that directory. Extend TestReviewTask_PairStandsWhileOriginHoldsTheBranch, or the existing test of ClearDoneRun, with a done review whose pair and board entry are gone while origin holds the branch, and compare origin's refs. Add the record to the PATTERN-run-records background if that file lists run records. Unverified: that the status commit carries a new file of the run directory as it carries the child-recipe record.
- `F3` (BLOCKING): The new review flow test hand-writes board.json, another module's record, which PATTERN-test-stand-ins forbids Fix: Replace the writeHubBoard call with the board's own writer, as TestFile in internal/reviewtask does: boardengine.OpenHub(h.Path), then UpsertTask with slug login, title, kind task, labels, recipe sampler and origin_branch login, then SetStatus(slug, &status) with status from boardengine.RunStatus("running", "Run-Shed"). Leave the older callers of writeHubBoard alone. Unverified: that SetStatus admits a run status straight from draft.
- `F4` (BLOCKING): TestHeadOf writes GitHub's answers by hand, now with a title and a body, where PATTERN-test-stand-ins asks for recordings of the real service Fix: Build each row's github.PullRequest by unmarshalling a recorded answer kept under internal/reviewtask/testdata, with a note beside it naming the command, the date and the API version. Pull request 6 of Knatte18/lym-test, the one head_realgithub_test.go names, gives the open row through `gh api repos/Knatte18/lym-test/pulls/6`. Record the fork, merged and closed rows from real pull requests of such kinds, and cut the recordings to the fields headOf reads. Unverified: which pull requests offer those states and whether a merged one with its repository gone can be recorded; drop a row no recording covers and say so in a Loosened-Check trailer.
- `F5` (BLOCKING): taskLabel repeats the literal research that boardengine.LabelResearch already declares, against PATTERN-code-conventions' one named constant Fix: Delete the taskLabel constant and its comment, and use boardengine.LabelResearch in taskFields; file.go already imports boardengine and the constant is exported from internal/boardengine/labels.go.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add review-branch-own-session --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule review-branch-own-session --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue review-branch-own-session --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept review-branch-own-session` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/review-branch-own-session/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/review-branch-own-session/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/review-branch-own-session/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/review-branch-own-session/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/review-branch-own-session`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add review-branch-own-session --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/review-branch-own-session`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept review-branch-own-session` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue review-branch-own-session` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/review-branch-own-session`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
