---
round: 2
cause: decision
unreadable: false
live_red: false
at_hard_cap: true
---
# Escalation — review segment `Code-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `queued-compact-resent` has stopped at round 2 and is `awaiting` a decision.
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

- `F1` (LOW): A command seen queued confirms with nil when the window closes, before it runs, and CompactedSince is not read; the Goal's Idea asks for a wait until it runs. The record's ruling arbiter-r1-c3c9ea accepts this, but no added entry is listed, so the format keeps the held finding open. Fix: Defer to the run's parent. The two choices: accept the nil confirmation as ruling arbiter-r1-c3c9ea already does (the turn it waits behind can outlast any submit window; the compact's own session start inside the window and the retry check back it up), recording it as an added entry so this finding resolves; or build a wait in confirmPasted in internal/shuttleengine/send.go that holds a queued send until a turn end past sentAt and then reads Runner.CompactedSince for a compact, with a bound no record sets today.
- `F2` (LOW): When the queued reading misses, a queued compact fails as taken for a prompt, and a creel retry that reads the session idle after the turn's Stop but before the compact's SessionStart line types the compact again. Ruling arbiter-r1-adf42d accepts the gap; no added entry is listed, so it stays open. Fix: Defer to the run's parent. The two choices: accept the gap as ruling arbiter-r1-adf42d does, since it needs the queued reading (now tied to the command's own message line in Claude.QueuedInput, internal/shuttleengine/claudeengine/session.go) to miss first, recording it as an added entry; or build a hold in retryLanded that returns ErrSessionBusy while a turn end lies past the record's offset with no session start of the landing source after it, under a new bound setting no record names. Unverified: whether the readiness reading takes the pane as ready during a compaction; no live pane was read.
- `F3` (LOW): retryLanded takes any session start of the landing source past the record's offset, an auto-compact or an operator's own clear or compact included, as the command's own effect, so the retry types nothing. Ruling arbiter-r1-740799 accepts this; no added entry is listed, so it stays open. Fix: Defer to the run's parent. The two choices: accept it as ruling arbiter-r1-740799 does, since a session of that source restarted anyway and the next send clears the record, recording it as an added entry; or build a tie between pendingSend (internal/shuttleengine/rundir.go) and the command's own session start, which no signal the code reads carries today: pendingSend holds Text and EventsOffset only, and a session-start signal carries its source but not its cause.
- `F4` (LOW): Reload-plugins and remote-control pass no landing source, so a resend of one whose queued reading missed is typed again without checking whether the earlier one ran. Ruling arbiter-r1-e217a5 accepts this gap; no added entry is listed, so it stays open. Fix: Defer to the run's parent. The two choices: accept the gap as ruling arbiter-r1-e217a5 does, recording it as an added entry; or build a reading for remote-control from its connection record (remoteControlCheckpoint and awaitRemoteControl in internal/shuttleengine/session.go) so retryLanded types nothing once a connection is recorded past the earlier paste. Reload-plugins has no signal to read.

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
Record every other call on the run with `lym loom decision rule queued-compact-resent --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling accept queued-compact-resent` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/queued-compact-resent/_lym/reviews/code/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/queued-compact-resent/_lym/reviews/code/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/queued-compact-resent/_lym/reviews/code/round-2-bouncer-verdict.md`.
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
2. On the ground of the operator decision you applied, record the segment's outcome with the one option this round has.
This round is at or past the perch's hard cap, so the segment can only be accepted:
   - `lym loom circling accept queued-compact-resent` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/queued-compact-resent`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
