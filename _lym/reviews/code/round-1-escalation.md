---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `parked-run-state` has stopped at round 1 and is `awaiting` a decision.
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

- `F2` (MEDIUM): lym tender resume of a parked run that a pause intent holds sets the pause aside, reads Parked and refuses with the parked way forward, so the pause cannot be lifted while the run is parked and the way forward's dobby resume never comes while the pause covers it; D6's list of verbs that set Park aside leaves tender resume out Fix: The parent chooses one of two. Either accept the gap: a paused parked run is unpaused only after a goto or a cancel clears its mark, and the code stays as it is. Or add Park: true to resumeAside in internal/tendercli/runintents.go, with a row in the tender resume test over a parked, pause-intent run that wants the lift to go through, which widens D6's list of verbs that set the park aside.
- `F8` (LOW): A working plan-ahead record that does not decode fails every goto after its move with the way forward 'run the same goto again', which can never succeed, and TestParkedGoto_OverRealHub asserts that text for exactly that case Fix: The parent chooses one of two. Either accept that D6's 'the same goto again' stays the way forward even for an undecodable record. Or give the decode failure its own way forward, one that repairs the record through a lym verb, and change the corrupt-record row of TestParkedGoto_OverRealHub to assert it. No such verb was found in this review.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): cancelAside does not set Park aside, so lym batten cancel of a parked run judges it Parked and refuses at cancel.go:354 before clearRunPhase runs; the refusal's way forward names lym batten cancel, which refuses again, and the new park-mark clear never runs for a parked run, against D6's rule that a cancel and the discard set Park aside Fix: In internal/battencli/cancelcmd.go set cancelAside to runfsm.Aside{Cancel: true, Pause: true, Hold: true, ShedPause: true, PushOwed: true, Park: true} and add the park to its doc comment's list of what a cancel resolves itself. Add a row to TestCancelVerdict in internal/battencli/cancel_test.go over runfsm.Records{BattenFound: true, BattenStarted: true, ChildFound: true, Child: shedengine.Status{State: shedengine.StateRunning}, ParkedAt: 'Ahead-Await'} with empty inputs, wanting runfsm.AnswerAct and an empty reason; unverified that the row fails once Park is dropped from cancelAside, which it should, since Judge then derives Parked and Act waits.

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

- `lym loom circling continue parked-run-state --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept parked-run-state` to proceed

Then resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/parked-run-state/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/parked-run-state/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/parked-run-state/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/parked-run-state/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/parked-run-state`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add parked-run-state --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/parked-run-state`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept parked-run-state` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue parked-run-state` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/parked-run-state`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
