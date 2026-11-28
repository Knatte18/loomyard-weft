---
round: 1
cause: decision
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `gate-reuse-green-tree` has stopped at round 1 and is `awaiting` a decision.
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

- `F4` (MEDIUM): The entry says any untracked file a test could read takes no reuse, but the clean check is git status --porcelain, which omits ignored files; the diff builds nothing for this and the change description narrows the point to non-ignored files with no recorded amendment Fix: The run's parent must choose. Either accept the gap, which internal/gatecli/doc.go already states as a bound (ignored files are outside the carry), and file it as a board note, leaving the code unchanged. Or build the check: in openGreen and stillGreen, also list ignored files (git status --porcelain -z --ignored, through gitexec) under the tier run directories and refuse the record when any is present outside the gate's own never-tracked directories; unverified which ignored paths a hub always holds (such as .lym and .scratch), which decides whether that check would ever allow reuse.
- `F8` (LOW): The entry says Finalize's post-merge gate and the batch gate reuse only an exact match, yet the inert-history carry still reuses an ancestor's pass on another tree for every key when gate.inert_paths is set Fix: The run's parent must choose. Either accept the inert carry for those gates, since gate.inert_paths names files no test reads, and file it as a board note, leaving the code unchanged. Or make carriesOverInert return false for a greenRun whose call is the Finalize or batch gate, by passing the gate key into openGreen's greenRun and comparing it with the named key constants gateslot holds; unverified which key constant names Finalize's post-merge gate in every run kind.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): A tier or guard step carried through package entries under the go scoper names no earlier run, so no reused_from and no stderr line, against the entry's "reports it as reused, naming the earlier run" Fix: In internal/gatecli/green.go, make greenRecord.covered also return the Run of every package entry it unions (for example a third result, runs []string, appended in entry order, "" kept for an entry with no Run). In subtract, when the case len(remainder) == 0 drops the invocation, append those runs to plan.reusedFrom, the same way the whole-entry branch appends whole.Run. Update the subtract table row "a package entry naming every target carries under the go scoper" in internal/gatecli/green_test.go to set Run on its entry and assert wantReused names that run, and keep the covered table's call site compiling. This also covers carried guard steps, since recordPass always writes a guard step's pass as a package entry (case run.guardStep).
- `F2` (BLOCKING): New comments name the config key gate.gates.<key>.reuse by its bare field name, which PATTERN-config-key-names forbids Fix: In internal/gatecli/green.go, rewrite the greenRun.noReuse field comment ("a call whose gate key sets reuse to false") and the openGreen doc comment line ("a key that sets reuse to false carries nothing") to name the key in full as `gate.gates.<key>.reuse`, the form internal/gatecli/doc.go already uses for the same key.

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

- `lym loom circling continue gate-reuse-green-tree --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept gate-reuse-green-tree` to proceed

Then resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/gate-reuse-green-tree/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/gate-reuse-green-tree/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/gate-reuse-green-tree/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/gate-reuse-green-tree/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/gate-reuse-green-tree`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add gate-reuse-green-tree --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/gate-reuse-green-tree`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept gate-reuse-green-tree` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue gate-reuse-green-tree` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/gate-reuse-green-tree`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
