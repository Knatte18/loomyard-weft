---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `reed-replay-rewr-followup-f23a98` has stopped at round 1 and is `awaiting` a decision.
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

- `F2` (BLOCKING): The launch scripts are a worktree's never-tracked state placed outside `.lym`, which the PATTERN-lym-files rules forbid. The rules say never-tracked state lives under `.lym`, and the machine-wide section takes only a fact of the machine rather than of one hub. The diff adds a background bullet that admits they are a worktree's state, but no declared PATTERN change licenses the departure. Fix: The answer key asks for a directory sessions are not granted, which no `.lym` placement gives, so the constraint and the answer key conflict and the parent decides. Choice one: the parent declares a change to PATTERN-lym-files that admits per-worktree state a confined session must not reach under the per-user lym state directory, in a named lymdirs directory. The diff then lands that declared text in PATTERN.md's entry line and in the rule lines of pattern/PATTERN-lym-files.md (the Durable and ephemeral state rule and the Machine-wide state rule), replacing the bullet at line 76. Choice two: the parent accepts the departure for this task, and the commit carries a Pattern-Departure trailer naming PATTERN-lym-files and the reason.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The strand GUID, read from the session-writable reed.json on revive, is joined into the launch script path unchecked, so a GUID holding ../ places the script back inside the worktree and reopens the gap. Fix: In launchScriptPath's callers, stageLaunchScript (internal/reedengine/panebin.go) and Engine.removeLaunchScripts, refuse a strand GUID that is not one plain path element: reject a GUID that is empty, is `.` or `..`, or holds a path separator (check `filepath.Base(guid) != guid` or `strings.ContainsAny(guid, `/\`)`). In stageLaunchScript such a GUID logs a named logger.Warn and returns composedLine unchanged, the existing degrade path, so the line is typed and no file is written. In removeLaunchScripts it logs and skips that GUID, so no file outside the launch directory is removed. Add one row to TestStageLaunchScript_WriteFailureDegrades or TestStageLaunchScript in internal/reedengine/panebin_test.go with a GUID such as `../escape`: assert the payload is the composed line and that no file exists at filepath.Join(filepath.Dir(launchDir), "escape.sh").
- `F2` (BLOCKING): The launch scripts are a worktree's never-tracked state placed outside `.lym`, which the PATTERN-lym-files rules forbid. The rules say never-tracked state lives under `.lym`, and the machine-wide section takes only a fact of the machine rather than of one hub. The diff adds a background bullet that admits they are a worktree's state, but no declared PATTERN change licenses the departure. Fix: The answer key asks for a directory sessions are not granted, which no `.lym` placement gives, so the constraint and the answer key conflict and the parent decides. Choice one: the parent declares a change to PATTERN-lym-files that admits per-worktree state a confined session must not reach under the per-user lym state directory, in a named lymdirs directory. The diff then lands that declared text in PATTERN.md's entry line and in the rule lines of pattern/PATTERN-lym-files.md (the Durable and ephemeral state rule and the Machine-wide state rule), replacing the bullet at line 76. Choice two: the parent accepts the departure for this task, and the commit carries a Pattern-Departure trailer naming PATTERN-lym-files and the reason.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add reed-replay-rewr-followup-f23a98 --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule reed-replay-rewr-followup-f23a98 --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue reed-replay-rewr-followup-f23a98 --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept reed-replay-rewr-followup-f23a98` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/reed-replay-rewr-followup-f23a98/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/reed-replay-rewr-followup-f23a98/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/reed-replay-rewr-followup-f23a98/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/reed-replay-rewr-followup-f23a98/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/reed-replay-rewr-followup-f23a98`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add reed-replay-rewr-followup-f23a98 --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/reed-replay-rewr-followup-f23a98`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept reed-replay-rewr-followup-f23a98` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue reed-replay-rewr-followup-f23a98` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/reed-replay-rewr-followup-f23a98`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
