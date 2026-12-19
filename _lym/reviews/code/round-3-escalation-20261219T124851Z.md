---
round: 3
cause: decision
unreadable: false
live_red: false
at_hard_cap: true
---
# Escalation — review segment `Code-Bouncer`, round 3

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `boardengine-broad-flow-tests` has stopped at round 3 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F1` (LOW): The halving bar of the board entry's second Done-when item is not met: internal/boardengine's tier1 git calls are 4,090 against 5,382, where 2,691 or fewer was asked. The parent's ruling accepts that figure, and the finding stays open only because it is held by the parent. Fix: No target change remains. The ruling reads: "Accept 4,090 tier1 git calls (24% under 5,382) with no check dropped in place of the halving; the census puts 3,128 in the code under test and shared hub builds, beyond a test rewrite." Its premise holds on this tree: lym gate report's package_costs row for internal/boardengine tier1 reads 4,090, measured 2026-12-19T13:37:11 by a run on HEAD 2346c0cec, and _lym/landing/summary.md, the boardengine clause of docs/research/test-git-call-sources.md's preamble and its docs/research/README.md index entry all give 4,090. Leave the code and those figures as they are. The finding closes when an Added after Discussion entry settles it. Handed to you by the round's fixer, which found that no fix round can build it: F1 asks that internal/boardengine's tier1 git_calls, as lym gate report gives them, be 2,691 or fewer (half of the board's 5,382). This round cut them from 4,799 to 4,090 without dropping a check, and the rest is not reachable by rearranging test fixtures. A per-test census of the 4,090 gives 2,046 calls run by the code under test and 2,042 by fixtures. The hub template builds (543) and the fixtures of the one shared eight-pair reconcile hub (539) alone, added to the 2,046, give 3,128. Reaching the bar therefore takes dropping scenarios, and so checks, or changing production code or the hub builder, which are beyond this finding's site. Your call: accept 4,090 (a 24% fall, not the half the task asks for), or keep the bar and say which of those may be given up.

### BLOCKING findings of the round's review

- `F2` (BLOCKING): The run-scope subtest of TestReconcileOrigin_EndedRuns now takes hubforge.CopyRegistered(t, &reconcileTaskFinishedHub) after the test installs the process-global Bolt replayers with boardkit.InstallReplay(t) at its top (line 181). PATTERN-test-isolation's Hub fixtures section says: "A test that installs a process-global seam takes its copies before installing it." When this subtest is the first to copy the template, the template's build, publishReconcilePairs adding the two pairs through fabricengine, runs with the replayers registered. Fix: In internal/boardengine/originreconcile_integration_test.go, delete the boardkit.InstallReplay(t) call at the top of TestReconcileOrigin_EndedRuns (line 181). Call boardkit.InstallReplay(t) inside each of its three subtests instead, on the line right after the subtest takes its hub: after h := newReconcileHub(t, "land", ...) in the hub-scope subtest (line 227), after h := hubforge.CopyRegistered(t, &reconcileTaskFinishedHub) in the run-scope subtest (line 381), and after h := newReconcileHub(t) in the Bolt replay subtest (line 418). This is the order TestReconcileOrigin_OwnedElsewhere's subtests already use (lines 559-560, 615-616, 677-678). Each subtest still installs the replayers before its first reconcile, so no assertion changes. boardkit is already imported by the file. Unverified: whether the template's build gives a different result with the replayers registered; the fix rests on the PATTERN rule's text, not on a failure seen.
- `F3` (BLOCKING): newOwnerFixture rebuilds the copied fixture's paths from literals that other functions also write: "remote.git" (line 110), which newBareRemote in sync_integration_test.go:37 also writes, and "side", "hub" and "other" (lines 108, 111, 112), which buildOwnerFixture also writes (lines 120, 121, 186). PATTERN-code-conventions' Named constants rule says: "Writing a name or path that can go stale: one named constant, declared once and referenced everywhere, never a repeated literal." A rename in the builder or in newBareRemote leaves the copy's paths pointing at nothing. Fix: In internal/boardengine/ownerset_integration_test.go, have buildOwnerFixture return the *ownerFixture it built (bare as newBareRemote returned it, boardDir, otherDir as filepath.Join(side, "other"), seedHead), as it did before this change. Keep that *ownerFixture on ownerTemplate in place of the seedHead field. In newOwnerFixture, derive each path of the copy from the template's fixture: take filepath.Rel(template.root, path) and join the result onto the copy's root, for bare, boardDir and otherDir. Then delete lines 108-113's literals, so "side", "hub", "other" and "remote.git" each stay written only where buildOwnerFixture and newBareRemote make the directories. The bare path keeps its filepath.ToSlash form only in the git config the builder writes; filepath.Rel cleans both separators, so the derived bare path is native, as line 110 gives it today.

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
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/boardengine-broad-flow-tests/_lym/reviews/code/round-3-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/boardengine-broad-flow-tests/_lym/reviews/code/round-3-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/boardengine-broad-flow-tests/_lym/reviews/code/round-3-bouncer-verdict.md`.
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
