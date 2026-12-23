---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `beam-ready-own-squash-merge` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F4` (LOW): The goal's first item asks that a parent whose commits combine to the beam's tree lands without another merge, but with a recorded pull request still open the state on GitHub decides alone, so such a beam goes through a merge-in, a gate and an empty squash merge on GitHub. Fix: Choose one. Accept the gap: name it in `_lym/landing/summary.md` under the design decisions, since an open pull request is the operator's review and its merge settles it on GitHub. Or build it: in `beamOnUpstream`, when the recorded pull request is open, also ask `upstreamEqualsBeam(head)`; the landing then has to close that pull request on GitHub before `dropBeamRecord`, or it is left open with no record of it, and it must happen only after the review has ended.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): A merged recorded pull request is recorded as landed without checking that the local parent received the work, so a pull request merged into another base, a hub with pushes skipped, a parent with no upstream or a fetch that lacks the merge ends in Done with the beam's work missing from the parent. Fix: Four edits. (1) internal/pullrequest/client.go: add `Base string` (the base branch) and `MergeCommit string` (the commit the merge left on it, meaningful only for a merged pull request) to `Status`, and fill them in `(*Client).Status` from `pull.GetBase().GetRef()` and `pull.GetMergeCommitSHA()`. (2) internal/landingshed/finalize_mergedbeam.go: have `beamOnUpstream` also return the merge commit, and answer not landed when `status.Base` is not `fz.deps.ParentBranch`. (3) In `landMergedBeam`, for a recorded pull request, after `syncForMergedBeam` returns nil and before `landHeld`, go on only when `fz.parentHoldsWork()` is true or `fz.deps.IsAncestor(mergeCommit, "refs/heads/"+fz.deps.ParentBranch)` is true; otherwise return nil, so the deferred release frees the lock and the ordinary landing merges the work. `parentHoldsWork` alone is not enough, since it reads false once the parent changed the same lines after the merge. `IsAncestor` returns an error, not false, for a commit the repository lacks or an empty name, so log that error at Warn and return nil too. (4) internal/beamcli/land.go `mergedWithEveryCommit`: answer false when `status.Base` is not `side.ParentBranch`, so the dobby does not flag such a beam and `ready` does not pass its parent. Tests: the scripted merged statuses in internal/landingshed/finalize_pr_test.go and internal/beamcli/land_test.go then need `Base` and `MergeCommit`, and the merged rows of `TestFinalize_PullRequest` need `deps.IsAncestor`, which that file does not set today. Add one row there with a merged pull request whose merge commit the parent lacks after the sync, expecting the ordinary parent-side merge (`wantMerges: 1`).

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add beam-ready-own-squash-merge --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
Record every other call on the run with `lym loom decision rule beam-ready-own-squash-merge --by parent`, and file only work the run does not do as a board note in the task's project.
The verbs that record the segment's outcome:

- `lym loom circling continue beam-ready-own-squash-merge --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept beam-ready-own-squash-merge` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/beam-ready-own-squash-merge/_lym/reviews/code/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/beam-ready-own-squash-merge/_lym/reviews/code/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/beam-ready-own-squash-merge/_lym/reviews/code/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/beam-ready-own-squash-merge/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/beam-ready-own-squash-merge`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/beam-ready-own-squash-merge`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept beam-ready-own-squash-merge` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue beam-ready-own-squash-merge` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/beam-ready-own-squash-merge`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
