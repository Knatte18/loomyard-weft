---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `language-format-lint` has stopped at round 1 and is `awaiting` a decision.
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

- `F5` (MEDIUM): A carried pass is never a run on the tree, so Finalize's exact-tree gate key runs every tier again on a tree that formatting alone changed, while the goal says such a tree keeps its green result with no tier run again. Fix: The parent rules between two choices. Accept the gap: Finalize keeps standing only on a pass run on its own tree, and the change description says so as a departure from the goal. Or build the carry for Finalize: let formattedCarries keep RanOnTree from the entry it copies, so gatecore's exact-tree rule takes a pass carried over a format commit, and add that case to the green_test row that today asserts the exact-tree lookup finds nothing.
- `F6` (MEDIUM): The Loosened-Check trailer of commit 62283f4813bc for the removed TestGofmt_ModuleFilesAreFormatted gives a reasoned cause and no measured one. Fix: Leave the removal in place, since the goal asks that the gate never check formatting, and defer this finding to the run's parent: no figure the branch holds names a measured cause for the removal.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The arras Weave row and the sampler Sampler-Session row end with no format step, so a run whose code review approves at once lands its writer's code unformatted, and with the gofmt check deleted nothing catches unformatted Go. Fix: Run the format step where the build row of each recipe ends, before the next row. In arras the Weave row ends at Webster's own verify gate (websterengine.NewVerifyGate, internal/websterengine/runlevel.go:793), which WithFormatStep does not wrap; in sampler the Sampler-Session row has no gate at all (contracts/recipes/sampler-recipe.yaml:104-107). Code-Bouncer's on_done goes to Drift-Recheck, so Code-Burler-Fix, the only wrapped gate in those recipes, runs only when the review has findings. Call env.FormatStep over env.VerifyMergeBase once the Implementer row's producer (internal/shedrecipe/entries_implementer.go) and the SamplerSession row's producer have finished their build and before they return Done, so the following Drift-Verify and review rows see the formatted tree. Unverified: whether a format commit made after Webster's run returns trips any of Webster's fix-commit checks; the change description gives that as the reason the Webster gate was left out, so place the call after Webster's run has fully ended. Then correct the change description's design bullet that claims the row's own verify gate already formats the branch, which holds only for the darn and hardener recipes.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add language-format-lint --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule language-format-lint --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue language-format-lint --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept language-format-lint` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/language-format-lint/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/language-format-lint/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/language-format-lint/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/language-format-lint/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/language-format-lint`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add language-format-lint --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/language-format-lint`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept language-format-lint` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue language-format-lint` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/language-format-lint`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
