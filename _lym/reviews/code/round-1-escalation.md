---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `orch-role-render-active` has stopped at round 1 and is `awaiting` a decision.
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

- `F6` (MEDIUM): The Goal's Bounds aim of about half the bytes an orch on a loomyard-like hub reads at start is not met. All four request keys may be set per task, so every pointer renders on every hub. orch-role.md drops from 44,672 to 36,553 bytes (about 18%), and role-autonomy.md from 22,472 to 20,545 bytes before rows are left out. The change description admits the shortfall, but no record entry accepts it. Fix: Leave the code in place and defer this finding to the run's parent. The Goal's own per-task rule makes every pointer render, so the diff cannot reach the byte aim without a ruling. The parent either accepts the reached figure as it stands, or files a board note for a new task that makes further cuts, such as a per-task signal that renders a pointer only for a run that sets the key.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The Debug log in keyOn names a config key as separate module and key attributes, not in full as <module>.<dotted path> rendered by configengine.KeyName, against PATTERN-config-key-names. Fix: In internal/orchcli/rolerequests.go keyOn, replace the attributes `"module", key.module, "key", key.path` with one attribute `"key", configengine.KeyName(key.module, key.path)`, and add the import github.com/Knatte18/loomyard/internal/configengine. This is the form internal/hubgeom/beammodes.go:229 uses. configengine.KeyName is exported and already used by configreg, which orchcli imports.
- `F2` (BLOCKING): rolerequests.go declares new copies of names that already exist as constants, against PATTERN-code-conventions' named-constants rule. The copies are the module names "loom" and "drift" and the key paths "discussion.review_ask_parent", "code.review_ask_parent", "judge_ask_parent" and "notify_parent_on". Fix: Declare each name once in its owning engine and reference it from orchcli. (1) Export the loom module name in internal/loomengine, replacing the unexported `loomModule` at config.go:786, and use it for loomConfigModule. (2) Export driftengine's `configModule` (config.go:33) and `keyJudgeAskParent` (config.go:117), and use them for driftConfigModule and the drift path. (3) Move the key paths `discussion.review_ask_parent`, `code.review_ask_parent` and `notify_parent_on` into exported loomengine constants. Point internal/loomcli/parentseatwiring.go:32-35 and internal/loomcli/rownotice.go:20 at them, and use them in roleRequestKeys. Then delete the loomConfigModule and driftConfigModule constants in rolerequests.go. orchcli cannot import loomcli, since loomcli imports orchcli. Neither driftengine nor loomengine imports orchcli directly. A transitive import cycle through either engine is unverified: I grepped only for direct imports.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add orch-role-render-active --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
File every other call as a board note for a new task with `lym board upsert` and kind note.
The verbs that record the segment's outcome:

- `lym loom circling continue orch-role-render-active --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept orch-role-render-active` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/orch-role-render-active/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/orch-role-render-active/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/orch-role-render-active/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/orch-role-render-active/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/orch-role-render-active`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add orch-role-render-active --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/orch-role-render-active`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept orch-role-render-active` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue orch-role-render-active` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/orch-role-render-active`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
