---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `format-after-gate-csharp-imports` has stopped at round 1 and is `awaiting` a decision.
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

- `F4` (MEDIUM): The board entry asks for dotnet format style --diagnostics IDE0005 --severity info --include <files>; the diff runs --severity hidden and adds a project argument, and the record has no entry licensing either Fix: Leave the code in place and defer this finding to the run's parent. The parent rules whether --severity hidden and the project argument stand: the writer's reason, in the change description and docs/dotnet-hub.md, is that under info the command exits 0 and removes nothing, since IDE0005's default severity is hidden, and that a worktree root can hold no project or several. Or the parent asks for info as the entry names it.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): TestStepRun fills Step.Build with a hand-written stand-in for gatecli.BuildWorktree, the module that fills the seam in production, against PATTERN-test-stand-ins Fix: In internal/unusedimports/step_integration_test.go, drive the real build. Build the fixture inside a hub from hubforge.CopyHub(t, hubforge.Shape{Anchor: "."}) (as internal/gatecli/worktreebuild_integration_test.go does): write the C# files under h.PrimeWorktree(), commit the base and the branch commit there with gitkit, and set Step.Root to h.PrimeWorktree(). Set Step.Build to a wrapper that counts its calls and passes each one to gatecli.BuildWorktree(ctx, h.Location, cfg, "test build", out), which PATTERN-test-stand-ins admits as a counting wrapper over the real module. cfg is a gateslot.Config{Slots: 1, Build: gateslot.BuildStep{Command: ..., TimeoutMin: 1}}: for the kept row a command that passes, and for the put-back row one that rewrites Lib/Old.cs and exits 1, such as printf '// touched by the build\n' > Lib/Old.cs; exit 1. Assert the put-back note against BuildWorktree's own error text, gate.build exited 1. For the no-build row, keep Build nil. Unverified: that the prime worktree of a copied hub stays clean for verifytree.DirtyPaths once the fixture commits land, which I did not read in hubforge. gatecli does not import unusedimports, by the importer grep, so the test import makes no cycle.
- `F2` (BLOCKING): The diff declares buildKey = "build" in gateslot while gatecli keeps its own buildKey = "build", so the key name is declared twice, against PATTERN-code-conventions' one named constant Fix: In internal/gateslot/keynames.go, rename the new unexported buildKey to the exported BuildKey and update its uses in gateslot (keynames.go BuildKeyName and the config.go category map). In internal/gatecli/keynames.go, change buildKey = "build" to buildKey = gateslot.BuildKey, as the same const block already aliases scoperKey = gateslot.ScoperKey and gatesKey = gateslot.GatesKey.
- `F3` (BLOCKING): The diff declares dotnetProgram = "dotnet" a second time beside sourceformat's own dotnetProgram, against PATTERN-code-conventions' one named constant declared once Fix: In internal/sourceformat/format.go, rename dotnetProgram to the exported DotnetProgram and update its uses in that package. In internal/unusedimports/remover.go, delete the local dotnetProgram constant and use sourceformat.DotnetProgram, adding the sourceformat import to that file; the package already imports sourceformat in step.go, so no new dependency arises.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add format-after-gate-csharp-imports --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule format-after-gate-csharp-imports --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue format-after-gate-csharp-imports --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept format-after-gate-csharp-imports` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/format-after-gate-csharp-imports/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/format-after-gate-csharp-imports/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/format-after-gate-csharp-imports/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/format-after-gate-csharp-imports/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/format-after-gate-csharp-imports`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add format-after-gate-csharp-imports --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/format-after-gate-csharp-imports`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept format-after-gate-csharp-imports` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue format-after-gate-csharp-imports` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/format-after-gate-csharp-imports`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
