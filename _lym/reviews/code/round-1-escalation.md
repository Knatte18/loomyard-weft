---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `fabric-rules-into-core` has stopped at round 1 and is `awaiting` a decision.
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

- `F3` (MEDIUM): The board entry asks to move the rules that still live only in the engine and cut the engine tests to about one real-repository test per action kind and flow shape, but rules remain in the engine and top-level engine tests only fall from 472 to 462 Fix: Two choices. (1) Continue in this run: move the rules the change description lists as still in the engine (origin target selection for a reconcile, the pushed-path filter of a records commit, the sibling junction census, the git output parsers, the seed-push outcome) into internal/fabriccore as table rows, then delete the engine tests those rows cover, keeping one real-repository test per action kind and flow shape. (2) Accept this change as a partial step and have the parent file the remaining moves and the test cut as a board note for a new task. The record holds no Added after Discussion entry narrowing the goal, so the choice is the parent's.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The cut deleted engine tests and assertions whose behaviour no fabriccore row decides, so flows, engine contracts and engine-built messages lost their only test, against PATTERN-fabric-core's Tests rule and the board entry's licence to delete only what the new rows cover Fix: Restore each of these from the review base ae8ad96600064f94a1925095726eede770fafab9 (read the old text with `git show ae8ad966:<path>`), keeping the current file otherwise. (a) internal/fabricengine/resetpairwarp_integration_test.go TestResetPairCode_RemoteHalf: make the row at :321 run with `fabricengine.SyncOptions{SkipGit: true}` under its old name "SkipGit does not skip the remote update", pinning the contract destroy.go:2690 states, and restore the row "a repository with no remote resets the checkout alone". (b) internal/fabricengine/add_remoteleftover_integration_test.go TestRecordsBranchLive: restore the `opts` field, the row "origin-only weft branch under SkipPush is not live" and the `tc.opts` argument, plus its doc line, so `AddOptions.probesOrigins` (add.go:71) is pinned. (c) internal/fabricengine/config_driven_junctions_integration_test.go: restore TestHealthy_NarrowPathspecIsHealthy and its header lines, since `RepoWiredNames`'s union with the structural directories is an input to `fabriccore.JudgePairHealth`, not a row. (d) internal/fabricengine/openparent_integration_test.go TestOpenParent_PrunableParentDirRemoved: restore the assertion that the error contains `res.Branch` and its doc wording, since `no live pair for parent branch %q` is built at worktreelist.go:134. (e) internal/fabricengine/originjudge_integration_test.go TestReconcileOrigin_Snapshot: restore the replaced-history step asserting `fabriclayout.BranchRewritten`, the only real-reflog case of that state (originreconcile.go:269). (f) internal/fabricengine/pushowed_test.go: restore the rows BareTeardownRefusal, HandedOver, TakeoversError and Nil, which pin `pushFailuresOf`'s error matching. (g) internal/fabricengine/landingchain_integration_test.go TestMoveCodeTo: restore the row ATipNotDescendingFromBaseErrors. (h) internal/fabricengine/beamline_integration_test.go TestBeamLineCommits: restore the assertion that `BeamLineCommits(location, "")` errors naming `lym beam create`. (i) internal/fabricengine/junction_pattern_integration_test.go: restore TestStatus_ReportsOptionalJunctionUnhealthy, the only test of the `"warp " + reason.Detail` mapping that Status and PairComplete read (reconcile.go checkJunctionHealth). (j) internal/fabricengine/landing_integration_test.go TestPushPrimeCodeTip: restore, right after `requireOneFailedPush(...)`, the assertion that `fabricengine.PrimeCodeRefusalStands(h.Location)` returns true, nil; the remaining false-after-clear check passes an always-false body. Then raise `builderCallCap` in internal/fabricengine/builderbudget_test.go to the new total; that total is unverified, and TestEngineTests_StayWithinTheBuilderCallCap prints it when it is over the cap. Unverified: that each restored test still fails once the code it covers is broken.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the task's `beam.autonomy` is `full`, or cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so no decision enters the record, and `lym loom decision add` refuses.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
File every other call as a board note for a new task with `lym board upsert` and kind note.
Then record the segment's outcome with exactly one of:

- `lym loom circling continue fabric-rules-into-core --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept fabric-rules-into-core` to proceed

Then resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/fabric-rules-into-core/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/fabric-rules-into-core/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/fabric-rules-into-core/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/fabric-rules-into-core/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/fabric-rules-into-core`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add fabric-rules-into-core --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/fabric-rules-into-core`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept fabric-rules-into-core` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue fabric-rules-into-core` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/fabric-rules-into-core`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
