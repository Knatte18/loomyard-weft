---
round: 2
cause: decision
unreadable: false
live_red: false
awaits_operator: true
---
# Escalation — review segment `Code-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `reed-replay-rewrap` has stopped at round 2 and is `awaiting` a decision.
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

- `F9` (BLOCKING): The rebuilt wrap still reaches the pane through a file tented sessions can write: stageLaunchScript writes the composed line to <anchor>/.lym/reed/launch/<guid>.sh and the pane's shell, outside every tent, sources it only after its login shell boots, so a tented process of the worktree can replace the script in that window and run code outside tenter at a revival, the escape the goal asks to close. Fix: Offer the run's parent two choices. (a) Accept the gap for this task: leave the code as it is and state in _lym/landing/summary.md, under `## Design decisions`, that the revived line runs from a launch script under the anchor's .lym, which a tented process of the worktree can still rewrite before the pane sources it; the parent files a board note for a task that closes it. (b) Build it in this task: in internal/reedengine/spawn.go and internal/reedengine/panebin.go, stop running a revived or launched line from a file inside the anchor's .lym. Write the launch script under a directory tenter's policy does not grant to sessions, named through internal/lymdirs as PATTERN-lym-files requires. Or type a payload that carries the whole wrapped line, now that launchStrandLocked refuses control characters; that loses the short source statement the pane shows. Extend TestLaunchStrandLocked_LaunchScript to pin the new path. Unverified: whether the hub's _tenter policy grants writes to <anchor>/.lym/reed/launch (this hub's Bolt checkout holds no _tenter directory to read); the decision record states that lym verbs a tented agent calls write <wt>/.lym/reed.json, which lies in the same .lym tree. Also unverified: which directory, if any, tenter's policy leaves unwritable to sessions while reed can write it.

### BLOCKING findings of the round's review

- `F9` (BLOCKING): The rebuilt wrap still reaches the pane through a file tented sessions can write: stageLaunchScript writes the composed line to <anchor>/.lym/reed/launch/<guid>.sh and the pane's shell, outside every tent, sources it only after its login shell boots, so a tented process of the worktree can replace the script in that window and run code outside tenter at a revival, the escape the goal asks to close. Fix: Offer the run's parent two choices. (a) Accept the gap for this task: leave the code as it is and state in _lym/landing/summary.md, under `## Design decisions`, that the revived line runs from a launch script under the anchor's .lym, which a tented process of the worktree can still rewrite before the pane sources it; the parent files a board note for a task that closes it. (b) Build it in this task: in internal/reedengine/spawn.go and internal/reedengine/panebin.go, stop running a revived or launched line from a file inside the anchor's .lym. Write the launch script under a directory tenter's policy does not grant to sessions, named through internal/lymdirs as PATTERN-lym-files requires. Or type a payload that carries the whole wrapped line, now that launchStrandLocked refuses control characters; that loses the short source statement the pane shows. Extend TestLaunchStrandLocked_LaunchScript to pin the new path. Unverified: whether the hub's _tenter policy grants writes to <anchor>/.lym/reed/launch (this hub's Bolt checkout holds no _tenter directory to read); the decision record states that lym verbs a tented agent calls write <wt>/.lym/reed.json, which lies in the same .lym tree. Also unverified: which directory, if any, tenter's policy leaves unwritable to sessions while reed can write it.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add reed-replay-rewrap --by parent`.
Record every other call on the run with `lym loom decision rule reed-replay-rewrap --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- none while `beam.autonomy` is full or cannot be read: only the operator settles this round, so report back to your parent session
- `lym loom circling accept reed-replay-rewrap`, once that level reads lower than full

After a circling verb, resume the run with `lym loom resume`. This round is at or past the perch's hard cap and holds what no accept passes while beam.autonomy is full or cannot be read, so only the operator settles it: set beam.autonomy for the task to a readable level other than full for this one accept and run `lym loom circling accept reed-replay-rewrap`, or raise the perch's hard cap and run `lym loom circling continue reed-replay-rewrap`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/reed-replay-rewrap/_lym/reviews/code/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/reed-replay-rewrap/_lym/reviews/code/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/reed-replay-rewrap/_lym/reviews/code/round-2-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/reed-replay-rewrap/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/reed-replay-rewrap`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add reed-replay-rewrap --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/reed-replay-rewrap`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, which it is at `full` and at a level that cannot be read, run no circling verb and skip the resume step below.
This round is at or past the perch's hard cap and holds what no accept passes at that level:
report back to your parent session, which relays the operator's two ways forward named above, and the run stays `awaiting`.
Once the level reads one whose verdict for an accept is not `held`, `lym loom circling accept reed-replay-rewrap` ends the segment unconverged on this round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/reed-replay-rewrap`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
