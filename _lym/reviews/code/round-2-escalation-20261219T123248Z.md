---
round: 2
cause: decision
unreadable: false
live_red: false
at_hard_cap: true
---
# Escalation — review segment `Code-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `boardengine-broad-flow-tests` has stopped at round 2 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F1` (BLOCKING): The goal's second Done-when item is still unmet. The tree under review (d8202fee2) gives internal/boardengine 4,799 tier1 git calls in `lym gate report`'s package_costs row, the same as ffe69b6d1, against the board entry's 5,382, a cut of about 11% where at least half is required. The round's fixes touched only assertions and docs, the decision record holds no ruling, and the package's other git-running tests are as they were. Fix: Bar: the tier1 git_calls of internal/boardengine in `lym gate report`'s package_costs row, now 4,799 (measured 2026-12-19T13:14:17 by the code-burler-fix gate call on HEAD d8202fee2), against the board's 5,382; the target is 2,691 or fewer. The parent ruled this in scope, so it is writer work: rewrite the package's remaining git-running tests as a few broad flows over shared or registered hubs, as 42172d7c2 did for internal/fabricengine, and re-measure with `lym gate report` until the tier1 row reads 2,691 or fewer. Candidates, read but not verified to reach the bar, with no per-test figure on this tree: TestPush_BoardReplay (pushreplay_integration_test.go:104), whose subtests docs/research/test-git-call-sources.md:170-176 names among the heaviest; TestReconcileOrigin_OwnedElsewhere's per-subtest hubs (originreconcile_integration_test.go:497 onward); the shared hub-scope hub of TestReconcileOrigin_EndedRuns, which could move into a registered template the way hubtemplates_integration_test.go's templates do; and the per-test fixtures of holdwrite_integration_test.go, ownerset_integration_test.go, endedset_integration_test.go, registrysetter_integration_test.go and statuspushed_integration_test.go. Every check a rewritten base test made must still be made by a flow test, or be named in _lym/landing/summary.md and a Loosened-Check trailer. Then update the measured figure in summary.md's `## Git processes measured` and in the boardengine clause of docs/research/test-git-call-sources.md's preamble and docs/research/README.md's index entry. Unverified: that the candidates together reach 2,691. Handed to you by the round's fixer, which found that no fix round can build it: F1 asks that internal/boardengine's tier1 git_calls, as lym gate report gives them, be 2,691 or fewer (half of the board's 5,382). This round cut them from 4,799 to 4,090 without dropping a check, and the rest is not reachable by rearranging test fixtures. A per-test census of the 4,090 gives 2,046 calls run by the code under test and 2,042 by fixtures. The hub template builds (543) and the fixtures of the one shared eight-pair reconcile hub (539) alone, added to the 2,046, give 3,128. Reaching the bar therefore takes dropping scenarios, and so checks, or changing production code or the hub builder, which are beyond this finding's site. Your call: accept 4,090 (a 24% fall, not the half the task asks for), or keep the bar and say which of those may be given up.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): The goal's second Done-when item is still unmet. The tree under review (d8202fee2) gives internal/boardengine 4,799 tier1 git calls in `lym gate report`'s package_costs row, the same as ffe69b6d1, against the board entry's 5,382, a cut of about 11% where at least half is required. The round's fixes touched only assertions and docs, the decision record holds no ruling, and the package's other git-running tests are as they were. Fix: Bar: the tier1 git_calls of internal/boardengine in `lym gate report`'s package_costs row, now 4,799 (measured 2026-12-19T13:14:17 by the code-burler-fix gate call on HEAD d8202fee2), against the board's 5,382; the target is 2,691 or fewer. The parent ruled this in scope, so it is writer work: rewrite the package's remaining git-running tests as a few broad flows over shared or registered hubs, as 42172d7c2 did for internal/fabricengine, and re-measure with `lym gate report` until the tier1 row reads 2,691 or fewer. Candidates, read but not verified to reach the bar, with no per-test figure on this tree: TestPush_BoardReplay (pushreplay_integration_test.go:104), whose subtests docs/research/test-git-call-sources.md:170-176 names among the heaviest; TestReconcileOrigin_OwnedElsewhere's per-subtest hubs (originreconcile_integration_test.go:497 onward); the shared hub-scope hub of TestReconcileOrigin_EndedRuns, which could move into a registered template the way hubtemplates_integration_test.go's templates do; and the per-test fixtures of holdwrite_integration_test.go, ownerset_integration_test.go, endedset_integration_test.go, registrysetter_integration_test.go and statuspushed_integration_test.go. Every check a rewritten base test made must still be made by a flow test, or be named in _lym/landing/summary.md and a Loosened-Check trailer. Then update the measured figure in summary.md's `## Git processes measured` and in the boardengine clause of docs/research/test-git-call-sources.md's preamble and docs/research/README.md's index entry. Unverified: that the candidates together reach 2,691.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add boardengine-broad-flow-tests --by parent`.
Record every other call on the run with `lym loom decision rule boardengine-broad-flow-tests --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling accept boardengine-broad-flow-tests` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/boardengine-broad-flow-tests/_lym/reviews/code/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/boardengine-broad-flow-tests/_lym/reviews/code/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/boardengine-broad-flow-tests/_lym/reviews/code/round-2-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/boardengine-broad-flow-tests/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/boardengine-broad-flow-tests`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/boardengine-broad-flow-tests`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with the one option this round has.
This round is at or past the perch's hard cap, so the segment can only be accepted:
   - `lym loom circling accept boardengine-broad-flow-tests` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/boardengine-broad-flow-tests`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
