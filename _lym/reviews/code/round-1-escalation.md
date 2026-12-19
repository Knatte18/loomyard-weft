---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `baseline-stale-branch` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F2` (MEDIUM): The Change asks that, before the check fails a package whose branch lacks the baseline's landing, it either merge the parent and re-run or judge against the merge base's baseline. The diff does neither: the finding still fails the run, gaining only `LackedCommit`, a line clause and the merge as its way forward. The commit carries no `Pattern-Departure:` trailer and the record has no ruling. Fix: Leave the code as it stands and defer this to the run's parent, who chooses one of two. (a) Accept the hand-back form, in which the gate names the merge and the sent-back run performs it, as building the Change's merge-and-re-run branch, and rule so with `lym loom decision rule`. (b) Build the missing action: the verify site that receives a budget-only result with `BudgetBaselinesBehind` set merges the parent branch and re-runs the verify before it hands back, or the baseline record keeps the value each landing set, so a branch that lacks a landing is judged against the value its merge base held.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The new row hand-writes the answer to whether HEAD holds the landing commit through `commitsLacked: tt.lacked`, a stand-in for git that PATTERN-test-stand-ins forbids, so the ancestry read the fix rests on (`lacksCommit`, `fabricengine.CommitExistsAt`, `fabricengine.HeadContains`) is never driven by any test. Fix: In `TestBudgetJudgment`, drop the `lacked` field and the `commitsLacked: tt.lacked` seed from the `execution` literal. For the row that expects `LackedCommit`, build a real repository in the test (through `internal/hubforge`, or a hermetic git repository the run builds under `t.TempDir()`), with a commit that HEAD does not contain. Seed the baseline with `loweredBy` set to that commit's SHA, and set `e.location` to a `*lymcwd.Location` whose `HubPath` and `WorktreeName` join to that repository, since `lacksCommit` reads `e.location.WorktreePath()`. Add a second case in the same row set where HEAD does contain the seeded commit, so the finding keeps `costWayForward` and an empty `LackedCommit`. Unverified: whether `TestBudgetJudgment`'s fixtures can take a hubforge hub within the package's time budget; if they cannot, build the plain hermetic repository instead.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add baseline-stale-branch --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule baseline-stale-branch --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue baseline-stale-branch --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept baseline-stale-branch` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/baseline-stale-branch/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/baseline-stale-branch/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/baseline-stale-branch/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/baseline-stale-branch/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/baseline-stale-branch`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/baseline-stale-branch`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept baseline-stale-branch` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue baseline-stale-branch` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/baseline-stale-branch`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
