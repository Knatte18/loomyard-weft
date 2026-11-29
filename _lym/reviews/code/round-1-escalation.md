---
round: 1
cause: decision
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `arbiter-budget-escalations-task` has stopped at round 1 and is `awaiting` a decision.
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

- `F6` (MEDIUM): Under `unattended` the accept verb drops open BLOCKING ledger entries of class decision at a decision escalation, so an unattended accept, the arbiter's included, passes a round whose ledger still holds those BLOCKING entries open, while the amended entry bounds that nothing lands a round with an open BLOCKING finding at any cause; no added entry licenses the exemption, which only the change description argues. Fix: Leave the code in place and defer this finding to the run's parent: the choice is the parent's, and the record takes no new entry once this review has begun. The two choices are: (a) accept the exemption, which the parent files as a board note for a new task recording the ruling; or (b) drop the class-decision filter in unattendedAcceptHold so every open BLOCKING entry holds the accept, and turn the TestCirclingVerb_Records row 'unattended accept of a decision escalation whose open BLOCKING findings are all decision-class' into a TestCirclingVerb_Refusals row.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): A resume whose recorded budget decision the rules close is handed on, but the arbiter's accept or continue file stays pending on disk: the parent can record no decision of its own (the verb refuses with ErrCirclingDecided), and its routine `lym loom resume` applies the arbiter's accept, so at `false` (and for a green round under `unattended`) the arbiter's accept lands although D6 says the arbiter accepts a budget round only under `true`; that route also files no deferred-findings note. Fix: Withdraw the closed decision before handing on. In internal/shedadapters/circling.go add an exported `WithdrawCirclingDecision(runDir string, now func() time.Time) error` that archives the latest round's circling decision file through the package's `archiveStaleOutputs` (the same archive `retireContinue` in bouncer.go uses, but archiving only `circlingDecisionPath`, keeping the escalation record and parent notice so the round stays a pending escalation), and refuses a settled decision. Add a seam `WithdrawCirclingDecision func(producer string) error` to shedarbiter.Deps (wired in internal/loomcli/arbiter.go#arbiterDepsFor through loomrecipe.BouncerRunSubdir and loomengine.LoomReviewsDir, as the PendingCirclingDecision seam beside it is). In call.go#conclude, when resumePrecondition's problem comes from budgetPrecondition, call the seam before handOnWith and change budgetPrecondition's text in internal/shedarbiter/budget.go to say the recorded decision was withdrawn, so the parent records its own decision, instead of saying `lym loom resume` applies it. A withdraw that fails hands on with that failure named. Add a TestCall_VerdictOutcomes assertion that the decision file is gone after the closed-accept row, and drop the 'the recorded decision stands' clause from _lym/landing/summary.md's Design decisions.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which only the parent accepts. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so no decision enters the record, and `lym loom decision add` refuses.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
File every other call as a board note for a new task with `lym board upsert` and kind note.
Then record the segment's outcome with exactly one of:

- `lym loom circling continue arbiter-budget-escalations-task --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept arbiter-budget-escalations-task` to proceed

Then resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/arbiter-budget-escalations-task/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/arbiter-budget-escalations-task/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/arbiter-budget-escalations-task/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/arbiter-budget-escalations-task/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/arbiter-budget-escalations-task`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add arbiter-budget-escalations-task --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/arbiter-budget-escalations-task`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept arbiter-budget-escalations-task` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue arbiter-budget-escalations-task` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/arbiter-budget-escalations-task`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
