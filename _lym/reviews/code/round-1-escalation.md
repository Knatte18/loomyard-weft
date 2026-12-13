---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `queued-compact-resent` has stopped at round 1 and is `awaiting` a decision.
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

- `F2` (MEDIUM): The Goal's Idea asks that a queued command be waited for until it runs, read through CompactedSince for a compact. confirmPasted instead returns nil once the window closes (or at once without a landing source), and CompactedSince is not used. Only the change description gives a reason (summary.md: CompactedSince needs a turn end's transcript); no ruling licenses it. Fix: Defer to the run's parent. The two choices: accept that a queued command confirms with nil before it runs, since the turn it waits behind can outlast any submit window and the compact's own session start or the retry check backs it up; or build a wait that holds the send until a turn end past sentAt and then reads CompactedSince (Runner.CompactedSince in session.go) for a compact, with a bound the record does not set.
- `F3` (MEDIUM): When the single capture misses the queued hint, a queued compact still fails as taken for a prompt. The provider runs it once the turn ends. A creel retry that reads the session idle after that turn's Stop, but before the compact's SessionStart line is written, finds no session start and types the compact again. That is the Goal's case of a retry arriving while the command runs. Fix: Defer to the run's parent. The two choices: accept the gap, since it needs the queued reading to miss first; or build a hold. One way: retryLanded for a startsNoTurn send with a landing source returns a hold (ErrSessionBusy) while a turn end lies past the record's offset with no session start of the source after it and less than a bound has passed. That bound is a new setting no record names. Unverified: whether sessionReadiness (readiness.go:192) reads ready during a compaction. Its hook state after Stop reads idle, but the pane reading during compaction was not checked against a live pane.
- `F7` (LOW): retryLanded takes any session start of the landing source past the record's offset as the command's own effect, so an auto-compact or an operator's own clear or compact in that span makes the retry of a wanted compact or clear type nothing and report success; the record holds nothing that ties the session start to the paste. Fix: Defer to the run's parent. The two choices: accept it, since a session of that source restarted anyway and the record is cleared by the next send to the strand; or build a tie between the record and the command's own session start. No signal the code reads today carries one: pendingSend holds Text and EventsOffset only, and a session start signal carries its source but not the command that caused it.
- `F8` (LOW): The Goal asks that a resend of a session command first check whether the earlier one took effect. For reload-plugins and remote-control, retryLanded returns false since they pass no landing source, so one whose queued hint the capture missed fails as taken for a prompt and is typed again. The change description states the gap; no ruling licenses it. Fix: Defer to the run's parent. The two choices: accept the gap the change description states, since both write no session start; or build a reading for remote-control from its connection record. TurnOnRemoteControl already reads it through remoteControlCheckpoint and awaitRemoteControl in session.go. The reading would let retryLanded type nothing once the session records a connection past the earlier paste. Reload-plugins has no signal to read.

### BLOCKING findings of the round's review

none

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add queued-compact-resent --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule queued-compact-resent --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue queued-compact-resent --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept queued-compact-resent` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/queued-compact-resent/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/queued-compact-resent/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/queued-compact-resent/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/queued-compact-resent/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/queued-compact-resent`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add queued-compact-resent --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/queued-compact-resent`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept queued-compact-resent` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue queued-compact-resent` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/queued-compact-resent`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
