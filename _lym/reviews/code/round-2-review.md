---
verdict: BLOCKING
findings:
  - id: F10
    severity: BLOCKING
    class: design
    location: internal/fabricengine/broadguards_test.go:162
    summary: The new row RemoveKeepsATaskBranchHoldingUnlandedWork repeats coverage that DiscardsAnUnlandedTaskBranchUnderAnArchiveTag in broadflows_test.go already had at the base. That subtest removes a pair whose task branch holds an unlanded commit and fails with t.Fatalf unless the branch is kept. So the row is a redundant tier1 hub fixture, which PATTERN-test-speed forbids. It was added for prior F2, whose coverage gap did not exist.
    fix: "In internal/fabricengine/broadguards_test.go, delete the row named RemoveKeepsATaskBranchHoldingUnlandedWork from TestDestructionGate_RefusesOrActsPerCheck. Also delete the doc-comment line above the test that reads \"A removal of a pair whose task branch holds a commit its parent lacks takes the worktrees down and keeps the branch.\" Keep the row's one extra assertion by moving it into the subtest DiscardsAnUnlandedTaskBranchUnderAnArchiveTag of TestRemove_ArchivesTheRecordsTipAndTearsThePairDown in internal/fabricengine/broadflows_test.go. Replace `if _, err := h.Topology.Remove(l, slug, true, false, \"\"); err != nil { t.Fatalf(...) }` with `removed, err := h.Topology.Remove(l, slug, true, false, \"\")` followed by the same `if err != nil { t.Fatalf(...) }`. Below the existing check that the local task branch is kept at localTip, add `if removed.CodeBranchKeptReason == \"\" { t.Errorf(\"Remove(%s) CodeBranchKeptReason is empty; want why the branch was kept\", slug) }`. The later `res, err := h.Topology.DiscardTaskBranch(...)` still compiles, since res is new there. In that test's doc comment, extend the last line to say the removal keeps the unlanded task branch and reports why. Unverified: that the moved CodeBranchKeptReason assertion fails once fabriccore.RemovalResult stops filling the kept reason. The branch-kept check that already holds that behaviour is unchanged."
prior:
  - id: F1
    status: resolved
    answer: fabriccore.Action has Unrecorded. AddRule sets it on its ActionLockDirRestore and reconcile leaves it unset. runLockDirRestore appends KindDirCreated only when the action is not Unrecorded, and the change description no longer lists the difference.
  - id: F2
    status: resolved
    answer: "The row reaches runRefDelete for the local task branch, with OwnedPairCode and DirtyUnlandedWork and LandedOn the parent. It fails if branchDirtinessOf maps DirtyUnlandedWork to the checked-out declaration, since the worktree is gone by then. The finding's premise was wrong, though: broadflows_test.go's DiscardsAnUnlandedTaskBranchUnderAnArchiveTag already held that keep at the base. F10 raises the resulting redundancy."
  - id: F3
    status: resolved
    answer: A failed records prune now lists the records removal after it, which resolves the root itself. That removal's outcome decides whether the removal goes on, which matches the base removeSibling, whose best-effort prune was followed by removeWeftWorktree. With the root unresolved, the sibling removal fails with SiblingPathLeft false and the removal goes on to the leftover removal, the task-branch delete and the hand-over. RemovalFailure reports nothing, as the base did. AFailedRecordsPruneStillRemovesTheSibling pins this walk.
  - id: F4
    status: resolved
    answer: AddFacts carries SkipGit and SkipPush. AddRule sets Local on the resolve when either is set, and runWeftBranchResolve passes !action.Local, which equals the base opts.probesOrigins().
  - id: F5
    status: resolved
    answer: checkoutSteps, takeOverSteps and discardSteps are now checkoutRead, takeOverRead and discardRead. None of them keeps a field that only a removed runner used.
  - id: F6
    status: resolved
    answer: "doc.go, the runners.go header and the change description now make the narrower claim: runners that remove a worktree, a branch or operator content live in destroy.go, and bookkeeping runners may stay with their concern. Every such registry runner I read is in destroy.go."
  - id: F7
    status: resolved
    answer: The allowlist reason names removePendingRecord's os.Remove and both of its callers.
  - id: F8
    status: resolved
    answer: The case is now the row AFailedPairDoesNotStopTheNext in TestPruneEntries, and the separate top-level test is gone.
  - id: F9
    status: resolved
    answer: The executor.go header names the runner-map type and keepingLastError.
---

### [BLOCKING] The new guard row re-tests a kept task branch that a base test already covers

**Location:** `internal/fabricengine/broadguards_test.go:162`

**Issue:** The round-1 fix for F2 added the row `RemoveKeepsATaskBranchHoldingUnlandedWork`.
The row builds a broad hub and adds a pair.
It commits a file the parent lacks to the task branch, runs `Remove(h.Location, slug, false, false, "")`, and asserts that the task branch is kept and `CodeBranchKeptReason` is set.
The subtest `DiscardsAnUnlandedTaskBranchUnderAnArchiveTag` in `internal/fabricengine/broadflows_test.go:241` was already there at the base, and it drives the same path.
It commits `unlanded.txt` to the task branch, runs `Remove(l, slug, true, false, "")`, and stops with `t.Fatalf` unless the local task branch still points at that commit.
Force does not affect that path, because the task-branch delete carries no `Force`.
Both tests therefore reach the same `runRefDelete` call with `OwnedPairCode`, `DirtyUnlandedWork` and the parent as `LandedOn`, and both fail on the same bad mapping in `branchDirtinessOf`.
The new row adds only the kept-reason assertion, and it pays for a whole tier1 hub to do so.
PATTERN-test-speed allows few broad tests and none redundant.
The rubric also lists, as a finding, a review-fix test added for a finding that was no coverage gap, and F2's gap did not exist.

## Focus answers

- Branch deletes under the gate.
  `branchOwnershipOf` and `branchDirtinessOf` map every `Owner` and `Dirt` value the core sets to the declaration the base used at that site:
  - the removal's local task delete, the teardown child's two origin deletes and the remote-warp sweep;
  - the discard's local and origin deletes, add's leftover replacement, and the checkout, cleanup and reconcile undo deletes.
  For the local unlanded keep, a bad mapping would fail both the new row and the base subtest, and the new row does reach the delete it guards (F10).
  For the origin deletes under `DirtyUnlandedRemoteTip` (the teardown child's task delete and the remote-warp sweep), no test through an exported verb has origin's tip holding unlanded work.
  A mapping that let such a tip be deleted would pass every flow test.
  The rubric caps that gap at MEDIUM, and this incremental round takes new findings only at BLOCKING, so it is listed under Rejected rather than raised.
- Removal after a failed worktree outcome.
  I walked each failing action of the worktree list against the base `Removal` and `removeRun`:
  - the tag;
  - the task worktree removal;
  - the sibling removal, both with its path left and with it gone;
  - the records prune with the root unresolved;
  - the leftover removal and the task-branch delete.
  In every case the later delete and hand-over run or are skipped as at the base, and `RemovalFailure` returns the same failure the base `run.failed` held.
  The fabriccore tier0 gate passed: 1859 passed, 0 failed.
- Add under `--skip-git` and `--skip-push`.
  The resolve asks origin only when neither option is set, as the base `probesOrigins` did.
  The fetch, the records fast-forward and the leftover delete run only on facts that the skipped probes leave empty.
  `CommitRecordsPaths` pushes nothing and reads only `SkipGit`, and the core lists no commit under it, so `SyncOptions{}` there changes nothing.
- Runners that several verbs share.
  - `runLockDirRestore` records nothing for add (`Unrecorded`) and records `KindDirCreated` for reconcile, which matches the base.
  - The records `runWorktreeAdd` now creates the lock directory without recording it, as the base reconcile adopt did, which leaves add's later restore with nothing to do.
  - `runWorktreePrune` records `KindWorktreeRemoved` only for prune's code prune that names a path, at the same target and under the same admin-path condition as the base.
  - `runTag`, `runTagPush`, `runRefDelete`, `runCommit` and `runJunctionWire` reach the same recording helpers as each verb's base runner.

## Rejected

- No test drives an origin task tip that holds unlanded work through the teardown child or the remote-warp sweep. A bad `DirtyUnlandedRemoteTip` mapping would therefore delete it unnoticed. The rubric caps a missing test at MEDIUM, and this incremental round accepts new findings only at BLOCKING.
- The add's `runCommit` passes `SyncOptions{}` where the base passed the add's options. `CommitRecordsPaths` reads only `SkipGit` and never pushes, and the core lists no commit under `SkipGit`, so nothing changes.
