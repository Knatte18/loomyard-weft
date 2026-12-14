---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `tent-git-grants-drop` has stopped at round 1 and is `awaiting` a decision.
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

- `F4` (MEDIUM): Without landlock the lift of the shim root and host git root never takes effect, since userStateDir, probed whole and holding both, is reported writable with them and refuses through the generic message Fix: The parent chooses one. (a) Accept: on a host without Landlock every guarded path is writable, userStateDir included, so the start stays refused by the generic message whatever D9 lifts; the board note tenting-na-without-landlock covers making such a host run untented, and the TestTentReach row ALaunchThatCanWriteTheCodeStoresRefsWithoutLandlockStarts should then say in its comment that it pins only the lift, not a start a real host makes. (b) Build it here: in checkStart, while !enforced, return the report with no write refusal at all, so no guarded path refuses a start on a host without Landlock, and change TestTentReach's no-landlock rows to report userStateDir writable too; this widens D9, which exempts only its own probes.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): D8 and the ruling to merge main and bump tenter are not built, so the shipped policy still writes the code store and every tented start in a linked worktree is refused with a way forward that cannot clear it Fix: Carry out the record's added entry: T2 is on main as 1a67c514d (go.mod tenter v0.5.1), so merge main into this branch, then bump go.mod and go.sum to github.com/Knatte18/tenter v0.6.0. In internal/tenting/agentpolicy/grants.yaml remove the git-objects, git-refs and git-logs grants; rewrite the header's first reachable-item bullet so it names only the records store's (Bolt's common dir's) refs and objects and states the code store read-only inside a tent; rewrite the comment above git-common-dir to say a linked worktree's session writes only its own admin dir, the code store's objects, refs and logs being read-only, and that in a main checkout the git-dir grant covers the common dir. TestAgentPolicy_MatchesTenterLymAgentTestData in internal/tenting/agentpolicy_test.go must then pass against v0.6.0's cli/testdata/lym-agent/grants.yaml. Add the acceptance criteria's two tier-1 tests: a test of the shipped policy that parses agentpolicy/grants.yaml and asserts no grant with write access has a path at or under ${git_common_dir}/objects, ${git_common_dir}/refs or ${git_common_dir}/logs, and that git-shim-dir's access is exactly [read, exec]; and a tenter-driven test that starts a tented process under the shipped policy in a linked worktree, runs the real git by its full path to update a ref of the code store and asserts it fails, then writes the worktree's own index and asserts it succeeds. Unverified: that v0.6.0 is reachable from this machine's module proxy; if it is not, the run stays held as the ruling says.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add tent-git-grants-drop --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule tent-git-grants-drop --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue tent-git-grants-drop --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept tent-git-grants-drop` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/tent-git-grants-drop/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/tent-git-grants-drop/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/tent-git-grants-drop/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/tent-git-grants-drop/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/tent-git-grants-drop`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add tent-git-grants-drop --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/tent-git-grants-drop`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept tent-git-grants-drop` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue tent-git-grants-drop` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/tent-git-grants-drop`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
