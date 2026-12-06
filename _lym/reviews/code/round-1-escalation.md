---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `ts-beamcli` has stopped at round 1 and is `awaiting` a decision.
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

- `F3` (MEDIUM): The Goal's "move the package's decisions into code that does no I/O and test them as table rows at tier0" is not built; the summary waives it on the writer's own claim that most decisions already sit behind tier0 seams, with no record entry backing the waiver. Fix: The parent rules between two choices. Accept the waiver: the code stays as it is, and the summary's 'The tier0 layer was left as it is' bullet stands as the stated reason. Or build it: the fixer names each decision the remaining tier1 tests drive that no tier0 table row covers, moves it into an I/O-free function in internal/beamcli and adds it as rows to that package's tier0 table test. Unverified: which decisions those are, since the summary says only 'most' are covered and names none outside.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The change acts on the test-time-remeasure study but leaves its preamble and index entry saying nothing has acted on it, against PATTERN-research-preamble. Fix: In docs/research/speed/test-time-remeasure-2026-12-06/report.md, keep `status: open` and replace the preamble's `outcome` text "open; nothing has yet acted on the study." with one that opens with `open;` and names what this change did to `internal/beamcli`, for example "open; `internal/beamcli`'s tier1 serial phase was cut by running four of its serial tests in parallel, without the rewrite the study proposes; the other ranked packages are not yet acted on." Word it to match what the final diff does once F2 is settled. Put the same outcome text on the index entry's `Outcome:` line at docs/research/README.md:453. Change no other line of the report.
- `F2` (BLOCKING): The Goal's "few broad tests over one shared rig" is not built: every tier1 test still builds its own hub, and the diff swaps two per-test rigs for other per-test rigs. Fix: Fold the tests that each build their own `landingHub` rig into one broad parallel test that calls `landingHub(t)` once and runs each former test as a `t.Run` subtest over that rig: TestHubDobbyDeps_LandsOnlyAFlaggedBeam (dobbydeps_integration_test.go:728), TestHubLandDeps_MarkReadyCommitsAnUncommittedFlaggedRecord (:767), TestHubLandDeps_FileTaskReleasesTheTaskAndCodeReviewCapsReadTheHubConfig (:800), TestHubDobbyDeps_PullRequestRecordedReadsTheBeamLandingRecord (:887), TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick (:995) and TestHubDobbyDeps_LandNoticeReadsTheRunsWorktreeLayer (:1030). Do the same for the two `orchMailHub` tests, TestHubDobbyDeps_RunNoticePostCarriesTheRunsAutonomy and TestHubDobbyDeps_RunListingPostsARefusedAutonomy (dobbynoticestamp_integration_test.go:123, :238). Keep every assertion. Unverified: that each former test's writes, such as a land, a ready mark, a filed task or posted mails, leave the shared rig in a state the next subtest's assertions accept; order the subtests so they do, or keep a test on a rig of its own where they cannot, and say which in the change description. Re-measure tier1 twice on the final commit and replace the summary's final rows.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add ts-beamcli --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
File every other call as a board note for a new task with `lym board upsert` and kind note.
The verbs that record the segment's outcome:

- `lym loom circling continue ts-beamcli --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept ts-beamcli` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/ts-beamcli/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/ts-beamcli/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/ts-beamcli/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/ts-beamcli/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/ts-beamcli`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add ts-beamcli --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/ts-beamcli`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept ts-beamcli` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue ts-beamcli` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/ts-beamcli`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
