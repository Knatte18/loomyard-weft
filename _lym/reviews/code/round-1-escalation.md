---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `finalize-gate-scales-with-change` has stopped at round 1 and is `awaiting` a decision.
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

- `F2` (BLOCKING): The entry asks that a change to shared types still run every landing tier whole, but no code detects a shared type; a widely used type narrows to the classes that spell its name, and the diff's own doc says the narrowed landing no longer catches the references that never do Fix: This needs the parent to choose, since the entry names no test for what makes a type shared. (a) Build the rule: in narrowTiersByDir, keep the tiers of a group whole, printing the reason through assignShare's fallback line, when the derived dotnet share selects classes in more than one test project. A concrete cut for this is len(derived.share.modules) > 1 for a dotnet share; the python and typescript shares hold one module and need a cut of their own, such as more than one selected test file outside the changed file's own directory. Then name the rule in the narrowTiersByDir doc, in template.yaml:18 and in the summary's first Design decisions bullet. (b) Accept the gap: the parent records that a shared-type change narrows like any other, and the summary keeps its first Design decisions bullet. Unverified: whether a project-count cut matches what the operator means by a shared type.
- `F6` (MEDIUM): A narrowed .NET diff_only tier whose selected classes are none of its own still builds and starts the test host, with the class terms ANDed with its filter and no test discovered, so the slow tier still runs a build at landing for a change that reaches none of its classes Fix: This needs the parent to choose. (a) Build it: lym would need to know which test classes each tier's filter selects before the run, which no code reads today, then drop a tier whose filter excludes every selected class. (b) Accept the bound as the summary's fifth Design decisions bullet states it. Unverified: whether a vstest run that discovers no test passes the vstest counter or fails the tier. This review did not read the vstest counter's zero-test path, and a failure there would turn this into a landing that always fails.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): A diff_only tier whose narrowed share selects no test runs whole when it lacks shared_build, so a slow tier runs at landing for exactly the change that reaches none of its test classes Fix: In narrowTiersByDir (internal/gatecli/scope.go), after assignShare, give each tier of group.tiers whose share has noTests set and whose tier (cfg.Tier) does not set SharedBuild the empty share tierScope{} in place of the noTests share. scopeInvocations (internal/gatecli/tiers.go:320-345) then plans no invocation for it, as the go branch does for an empty DiffOnlyShare. Leave the computed, --base and --card forms (diffScopeByDir, dotnetScope, importScope) on their current rule. Update the narrowTiersByDir doc comment, the gate.tiers.<tier>.diff_only line of internal/gateslot/template.yaml:18, the dotnet paragraph of internal/gatecli/doc.go, and the third Design decisions bullet of _lym/landing/summary.md to say that a diff_only narrowing whose share selects no test runs that tier not at all. Add one assertion to the dotnet step of TestGateTest_ScopeFlows (internal/gatecli/scopes_integration_test.go): after an edit to a .cs file no test class names (the existing cs/Lib/Unused.cs edit of the shared_build step fits), a --gate finalize call with tier1 diff_only runs no tier1 invocation. Unverified: that the stand-in fixture's tier1 has no shared_build in the writeDotnet config without scopesSharedBuild.
- `F2` (BLOCKING): The entry asks that a change to shared types still run every landing tier whole, but no code detects a shared type; a widely used type narrows to the classes that spell its name, and the diff's own doc says the narrowed landing no longer catches the references that never do Fix: This needs the parent to choose, since the entry names no test for what makes a type shared. (a) Build the rule: in narrowTiersByDir, keep the tiers of a group whole, printing the reason through assignShare's fallback line, when the derived dotnet share selects classes in more than one test project. A concrete cut for this is len(derived.share.modules) > 1 for a dotnet share; the python and typescript shares hold one module and need a cut of their own, such as more than one selected test file outside the changed file's own directory. Then name the rule in the narrowTiersByDir doc, in template.yaml:18 and in the summary's first Design decisions bullet. (b) Accept the gap: the parent records that a shared-type change narrows like any other, and the summary keeps its first Design decisions bullet. Unverified: whether a project-count cut matches what the operator means by a shared type.
- `F3` (BLOCKING): The diff declares tierDiffOnlyLeaf, gatesKey and scoperKey in gateslot a second time beside internal/gatecli/keynames.go's own constants of the same names and values, against PATTERN-code-conventions' one-named-constant rule Fix: In internal/gateslot/keynames.go, export the three as TierDiffOnlyLeaf = "diff_only", GatesKey = "gates" and ScoperKey = "scoper", each with a doc comment, and use them in internal/gateslot/reinterpret.go's FlagDiffOnlyNarrowing. In internal/gatecli/keynames.go, set scoperKey = gateslot.ScoperKey, gatesKey = gateslot.GatesKey and tierDiffOnlyLeaf = gateslot.TierDiffOnlyLeaf, the way the block already takes busyQuitSecKey from gaterun, adding the gateslot import (gatecli already imports gateslot elsewhere, so no cycle arises). In gateslot, replace the "gates" literals at internal/gateslot/reinterpret.go:41 and :113 and internal/gateslot/config.go:762 with GatesKey, and keyName("scoper") at internal/gateslot/config.go:468 with keyName(ScoperKey).

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add finalize-gate-scales-with-change --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule finalize-gate-scales-with-change --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue finalize-gate-scales-with-change --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept finalize-gate-scales-with-change` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/finalize-gate-scales-with-change/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/finalize-gate-scales-with-change/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/finalize-gate-scales-with-change/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/finalize-gate-scales-with-change/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/finalize-gate-scales-with-change`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add finalize-gate-scales-with-change --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/finalize-gate-scales-with-change`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept finalize-gate-scales-with-change` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue finalize-gate-scales-with-change` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/finalize-gate-scales-with-change`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
