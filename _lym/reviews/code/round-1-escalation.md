---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `goal-evaluation` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F9` (MEDIUM): That an evaluation changes no source file rests on its instruction alone, and with Code-Review off a commit it makes would land unreviewed Fix: The parent chooses. Either accept the instruction as the only guard, since the evaluator is told to commit nothing; or have the run halt when its branch changes a path, as Dossier-File does through `DossierFileDeps.ChangedPaths` in internal/loomshed/dossierfile.go, which needs a new darn setting and a check on a row an evaluation runs, since Dossier-File runs only with `darn.dossier` on. Until the choice is made, leave the profile as it stands.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): Reaching the goal ends nothing: auto stays on, so open notes still become tasks and run after the final report, and a limit used up later is still told as a stopped budget Fix: Add a field `Reached bool` to `GoalRound` in internal/boardengine/goalround.go and set it in `RoundOf` from the `standing.Reached` it already reads. In `goalWorkOf`, before the BudgetReached case, return `goalWorkEnded` with the reason `the goal is reached` when `project.Round.Reached`; `recordGoalWork` then turns auto off once, as for a limit. In `tellReachedBudgets` (internal/dobbyengine/reachedbudget.go), skip a project whose `Round.Reached` is true, so neither the notice nor the user note asks to raise a limit for a reached goal, and a standing note is closed. Have `judgeGoal` in internal/beamcli/startgoal.go refuse a goal that `boardengine.StandingOf` reads as reached, its way forward naming a changed goal or a new approval. State the new end in the approval section of contracts/specs/board-policy-goal-spec.md, in the start-goal help, in the package doc of internal/dobbyengine and in docs/overview.md. Extend the auto-off case of TestStartReady_ReachedBudget in internal/dobbyengine/starts_test.go with a reached goal; do not add a test function.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add goal-evaluation --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule goal-evaluation --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue goal-evaluation --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept goal-evaluation` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/goal-evaluation/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/goal-evaluation/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/goal-evaluation/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/goal-evaluation/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/goal-evaluation`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/goal-evaluation`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept goal-evaluation` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue goal-evaluation` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/goal-evaluation`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
