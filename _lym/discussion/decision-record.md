## Goal

````markdown
Two faults in `lym fabric cleanup --remote`, both in `internal/fabricengine`.
The code readings are at 8b174ba86.

## A weft branch that exists on origin alone is never listed

Imported from [issue #471](https://github.com/Knatte18/loomyard/issues/471).

### What happened

`lym fabric cleanup --remote` reported no weft leftovers, while the weft origin still held three `<branch>-weft` branches
whose pairs were gone from the hub:

- one of a task that landed weeks earlier, whose task branch was deleted on the warp origin;
- one of a cancelled run;
- one of a pair removed after its review was done.

None of them had a local branch in the hub's weft repository any more.
The first two had a local archive tag `archive/<slug>/*` covering the branch's tip; the third was not checked before its removal.

The dry run printed only the protected primary branch in `entries`, and its `warp_entries` did not mention the weft branches either.
They were found by reading `git ls-remote --heads` on the weft origin by hand.

### Cause

`readCleanup` in `internal/fabricengine/cleanup.go` takes its branches from `listWeftBranches`, the local weft branches.
A weft branch that exists on origin alone is never enumerated, so `--remote` can only delete a remote copy of a branch that is also local.
`readRemoteWarp` in `cleanupremotewarp.go` does read the weft origin's branches, as `RecordsBranches`,
but uses them only to decide which warp branches are fabric-managed.

### Expected

With `--remote`, cleanup also lists a weft branch on origin that has no local branch, no live pair and no run another machine owns.
The dry run names it, and `--apply --remote` archives its tip and deletes it, leased on the observed tip as the other remote deletes are.

### Workaround

`lym fabric remove <slug> --remote` works on a pair that is already gone and deletes the weft branch on origin.
It needs the slug, which is what cleanup does not show.

### Not known

Why the weft branch of the landed task stayed on origin when its task branch was deleted.
The logs from that day are past retention.

## A squash-merged task branch is kept as not landed once the default branch has moved on

Imported from [issue #472](https://github.com/Knatte18/loomyard/issues/472).

### What happened

`lym fabric cleanup --remote` keeps two task branches on the warp origin with this reason:

```
<n> commit(s) on the remote branch are reachable from no other ref and not landed on the parent; if the work is disposable, delete it by hand with: git push origin --delete refs/heads/<branch>
```

Both branches had a merged pull request whose head commit is the branch's tip.
Both pull requests went into a parent branch other than the default branch, and that parent no longer exists on origin.
The default branch has moved on by 35 commits since.

### Cause

`checkUnlandedRemoteTip` in `internal/fabricengine/destroy.go` passes a tip in two cases:
another ref holds its commits, or `mergeChangesNothing` finds that merging it into the parent leaves the parent's tree as it is.
The sweep in `cleanupremotewarp.go` passes origin's default branch as that parent, whatever parent the task had.

A squash merge leaves the task's commits in no other ref, so only the second case can pass.
That case stops holding as soon as later work on the default branch edits the same lines:
the merge then conflicts or changes the tree, and the branch is kept for good.
The merge was not run to see which of the two it was for these branches.

### Expected

A branch whose tip is the head commit of a merged pull request counts as landed.
The sweep already reads the open pull requests, so the merged ones could come from the same place.
The archive tag push and the lease on the observed tip can stay as they are.

If that is not wanted, the reason should say that the check compares with the default branch as it stands now,
and name the merged pull request when there is one.
As worded, it says that landed work is not landed.

### Workaround

Compare the branch's tip with the merged pull request's head commit, then delete the branch by hand with the command the reason gives.
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - review-author-branch-swept-on-origin (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-f5e15e -->
- Ruled by arbiter on 2026-12-16, on finding F4, at round 1 at Code-Bouncer of run cleanup-remote-weft-only: Keep the author's branch. A weft branch only origin holds, whose slug has a local set-aside tag on a commit whose origin record carries the review mark, is listed as skipped with a reason saying a review pair stood here over that name and the branch is its author's, and is never archived or deleted on origin. A set-aside tag whose commit lacks the mark, as a replay makes, keeps nothing, and a tag or record that cannot be read keeps the branch. Cover the kept branch and the unmarked tag with a test, and state the rule in the review-pair section of pattern/PATTERN-pair-remote.md and the cleanup texts. Accept two gaps and name them in that section: a pair made by hand on another machine with no board entry, and a review pair whose slug differs from the slug its branch name gives.
<!-- /lym:ruling arbiter-r1-f5e15e -->
