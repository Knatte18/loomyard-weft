---
round: 2
cause: decision
unreadable: false
live_red: false
at_hard_cap: true
---
# Escalation — review segment `Code-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `hub-view-now` has stopped at round 2 and is `awaiting` a decision.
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

- `F6` (MEDIUM): No test runs readPullRequest, so its PR-Review gate and record paths are uncovered; the finding is held by the parent and no added entry settles it. Fix: The arbiter ruled on 2026-12-14 (arbiter-r1-802cd0): Accept the split coverage (a): landingshed's TestReadPullRequestFacts over records pullrequest.WriteRecord writes, plus hubview's TestInboxPanel rendering the A5 item, together meet D11's A5 criterion. The ruling's premise holds in the code: both tests exist and pass, and viewcli still may not import internal/pullrequest. The parent chooses one of two. (a) Accept the split coverage as ruled, with the end-to-end test left to the board note hub-view-now-followup-802cd0. (b) Build a test-support writer of the run's pull-request record in a package allowed to import internal/pullrequest, seed a run at PR-Review in TestListHubs and assert its A5 line on the inbox panel. No change to the target is asked until the parent chooses.

### BLOCKING findings of the round's review

- `F15` (BLOCKING): seedHaltedRun writes the beam module's config by hand, hubforge.SeedBoltConfig with the literal text autonomy halts, which PATTERN-test-stand-ins forbids; a config file of another module is written only by configengine.Set over that module's template. Fix: In internal/viewcli/hubs_test.go seedHaltedRun, replace the hubforge.SeedBoltConfig call with configengine.Set(fabricengine.ConfigDirs(h.Location), dobbyengine.ConfigSpec(), configengine.LayerDefault, []yamlengine.KV{{Key: dobbyengine.AutonomyKey, Value: <the halts level>}}), failing the test on its error. Take the level from its named constant, beamsetting.AutonomyHalts, converted to string if its type needs it. Add the imports configengine, dobbyengine, yamlengine and beamsetting as needed. The same call shape is used for beam config in internal/beamcli/dobbydeps_integration_test.go:929, and AutonomyKey's category in dobbyengine.ConfigSpec is CategoryNone, so the default layer takes it. Unverified: whether hubgeom.AutonomyQuietly reads the default layer from the Bolt checkout's files without a Bolt commit, which SeedBoltConfig made; if TestListHubs then no longer shows the halt under the operator's count, commit the Bolt checkout after the Set as SeedBoltConfig does (fabricengine.NewBolt(h.BoardDir()).Commit). Unverified: that the test still fails once readHalt's level read is broken.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add hub-view-now --by parent`.
Record every other call on the run with `lym loom decision rule hub-view-now --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling accept hub-view-now` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/hub-view-now/_lym/reviews/code/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/hub-view-now/_lym/reviews/code/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/hub-view-now/_lym/reviews/code/round-2-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/hub-view-now/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/hub-view-now`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add hub-view-now --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/hub-view-now`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with the one option this round has.
This round is at or past the perch's hard cap, so the segment can only be accepted:
   - `lym loom circling accept hub-view-now` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/hub-view-now`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
