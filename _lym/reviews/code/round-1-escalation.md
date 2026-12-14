---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `farm-tier1-cmd-lym-oom` has stopped at round 1 and is `awaiting` a decision.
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

- `F1` (BLOCKING): The diff bounds the dotnet compile, but the farm's own kill lines show the compile was never what put lym.test over 4096 MB, so the goal's find-why is unbuilt and the farm failure stays. Fix: The parent's ruling fixes the means (-maxcpucount:1 with DOTNET_gcServer=0), so the fixer cannot change the approach; defer to the run's parent with two choices. (a) Amend the ruling so the task bounds what the kill lines name: lym.test itself at 3032-3055 MB and one Go link process at 646-659 MB, against dotnet 176 MB plus csc 95-113 MB (kill lines in _bolt/.lym/gate/runs/20261214T074050Z-tier1-4126245.log, 20261214T074914Z-tier1-100817.log, 20261214T113545Z-tier1-2645478.log). That means either raising gate.memory_quit_mb for cmd/lym on the farm, a hub config write the hub orch or the operator applies from the prime worktree, or bounding the cmd/lym test that runs the linker (candidates by grep only, unverified which one ran: cmd/lym/crosscompile_test.go, main_integration_test.go, tierpurity_test.go, spawnobservability_test.go, treesitterlink_integration_test.go). (b) Accept the two settings as they stand and file the real cause, the binary's ~3 GB and the linker, as a board note for a new task. In both cases a new commit (never an amend) carries a Root-Cause trailer that names the cause the kill lines show, not the processor count.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The diff bounds the dotnet compile, but the farm's own kill lines show the compile was never what put lym.test over 4096 MB, so the goal's find-why is unbuilt and the farm failure stays. Fix: The parent's ruling fixes the means (-maxcpucount:1 with DOTNET_gcServer=0), so the fixer cannot change the approach; defer to the run's parent with two choices. (a) Amend the ruling so the task bounds what the kill lines name: lym.test itself at 3032-3055 MB and one Go link process at 646-659 MB, against dotnet 176 MB plus csc 95-113 MB (kill lines in _bolt/.lym/gate/runs/20261214T074050Z-tier1-4126245.log, 20261214T074914Z-tier1-100817.log, 20261214T113545Z-tier1-2645478.log). That means either raising gate.memory_quit_mb for cmd/lym on the farm, a hub config write the hub orch or the operator applies from the prime worktree, or bounding the cmd/lym test that runs the linker (candidates by grep only, unverified which one ran: cmd/lym/crosscompile_test.go, main_integration_test.go, tierpurity_test.go, spawnobservability_test.go, treesitterlink_integration_test.go). (b) Accept the two settings as they stand and file the real cause, the binary's ~3 GB and the linker, as a board note for a new task. In both cases a new commit (never an amend) carries a Root-Cause trailer that names the cause the kill lines show, not the processor count.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add farm-tier1-cmd-lym-oom --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule farm-tier1-cmd-lym-oom --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue farm-tier1-cmd-lym-oom --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept farm-tier1-cmd-lym-oom` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/farm-tier1-cmd-lym-oom/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/farm-tier1-cmd-lym-oom/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/farm-tier1-cmd-lym-oom/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/farm-tier1-cmd-lym-oom/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/farm-tier1-cmd-lym-oom`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add farm-tier1-cmd-lym-oom --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/farm-tier1-cmd-lym-oom`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept farm-tier1-cmd-lym-oom` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue farm-tier1-cmd-lym-oom` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/farm-tier1-cmd-lym-oom`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
