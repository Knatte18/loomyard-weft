---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/fabriccore/removal.go#removalTaskBranch
    summary: "The gate that guards the delete of a task branch still takes an equal tree as landed, so a beam's merge task whose merge changes no file can lose its branch, locally and on origin, while the beam lacks its commit."
    fix: "Have the core leave `Action.LandedOn` empty for a beam's merge task. `checkUnlandedWork` and `checkUnlandedRemoteTip` in internal/fabricengine/destroy.go then skip `mergeChangesNothing` and pass only a branch whose commits another ref holds, which the beam's own branch does once it has the task's head. Keep `Action.Parent` set, since the ownership check reads it. (1) Add a bool `LandsByAncestry` to `RemoveFacts` (internal/fabriccore/removal.go) and to `TeardownJob` (internal/fabriccore/teardownjob.go, json `lands_by_ancestry,omitempty`), each with a doc comment. The job must carry it, since the pair's origin record is gone when the child runs. (2) In `readUnderLock` (internal/fabricengine/remove.go), beside `facts.ParentBranch = origin.ParentBranch`, set it from `isBeamMergeTask(l, slug, origin)`, which is in the same package; when that read fails, set it true, so a doubt keeps the branch. (3) Copy it into both jobs `RemovalJob` builds. (4) In `removalTaskBranch`, `removalOwnBranchActions` and `teardownTaskDelete` (internal/fabriccore/teardownchild.go), set `LandedOn` to the parent only when it is false. Update the doc comments of the three functions and of `DirtyUnlandedWork` and `DirtyUnlandedRemoteTip` where they describe the landed check. (5) Extend existing tests, with no new top-level function: a row in `TestRemoval` whose `wantAction` has `Parent` \"base\" and an empty `LandedOn`, and whose `wantJob` carries the field; and a row in `TestTeardownChild` for the delete on origin. Whether `TestTeardownChild`'s rows can assert a whole action, as `TestRemoval`'s `wantAction` does, is unverified; add that field to its table if they cannot."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/finalize_queue.go#ownLandingCommit
    summary: "The test for an earlier run's landing reads the task branch as it stands now, so a run's own squash landing is rejected once a resumed run has merged the parent back in, and the parent's head, possibly another run's commit, is reported instead."
    fix: "In `ownLandingCommit`, test the found commit against the task's tip from before its merge-ins instead of the branch's current tip. Read `shedrun.ReadLandingRecord(fz.deps.KeptDir)` when `KeptDir` is set, as `ownCommitToSettle` in internal/landingshed/landingrecord.go does, and pass `rec.KeptTip` to `fz.deps.IsAncestor` as the ref; with no kept directory or an empty `KeptTip`, keep `refs/heads/<TaskBranch>`. `keepTaskTip` writes that tip before each merge-in and keeps it when the head is the commit the last merge-in left. One case stays open: a commit made after such a merge-in moves the kept tip past the landing, so say in the docstring that the test is against the kept tip. Correct the docstring and the sentence in internal/landingshed/doc.go that says a landing commit the task branch already holds is an earlier run's. In the existing case in internal/landingshed/finalize_landingrecord_test.go, make the scripted `IsAncestor` answer by commit and ref, since `run.held` ignores the ref today, and assert both outcomes: a commit the kept tip holds gives land111 and false, and one only the current task branch holds is returned as the run's own. That the case fails with the old test restored is unverified."
  - id: F3
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/fabricengine/landingchain.go#BuildLandingChain
    summary: "The ancestry rule applies to every TrueMerge link, so with `landing.squash` off an ordinary queued task whose work was squashed onto the parent by hand gets a merge commit with no file change, which the issue does not ask for."
    fix: "Limit the ancestry test to merge tasks. Add a bool `MergeTask` to `ChainLink` (internal/fabricengine/landingchain.go) and to `landingqueue.Entry` (internal/landingqueue/queue.go, json `merge_task,omitempty`), set the entry's field from `mergeIn` in `joinQueue`, copy it to the link in `leadBatch`, and test `link.MergeTask` in place of `link.TrueMerge` where `BuildLandingChain` picks between `IsAncestor` and `HoldsWork`. Keep `TrueMerge` for the second parent. An entry written by an older binary lacks the field and reads false, which gives the former tree test, so such a run is left out of the batch and lands by its own Finalize. Correct the function's doc comment, and remove the bullet about `landing.squash` from `## Design decisions` in _lym/landing/summary.md."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:18
    summary: "The change description says landing, teardown, cancel and the parent push all read `parentHoldsTaskWorkAt`'s one answer, but the check that lets teardown delete the task branch is a separate comparison in `internal/fabricengine/destroy.go`."
    fix: "In the first bullet under \"What changes:\", say that the landing, the read of whether a run is past its merge, cancel and the parent push read this answer. Add a bullet for the branch deletion as F1 leaves it: teardown keeps a merge task's branch, locally and on origin, until another ref holds its commits. Name the test rows F1 adds under `## Tests`."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedrun/landed.go#LandedCommit
    summary: "The comment on `EmptyDiff` says the field reports a landing that changed no code path, but a merge task's landing that changes no path is now recorded with it false."
    fix: "Reword the field comment to: \"EmptyDiff reports that the landing changed no code path on the parent branch and brought none of the run's work there.\" Follow it with the sentence \"A landing whose work is the history it merges is not empty.\" Change no code."
---

The landing itself is fixed.
A merge task whose merge changes no file now advances the beam by a two-parent commit, and the changed test of that case passes in tier1.
The issue's third outcome is not met: the gate that guards the branch deletion still compares trees.

### [BLOCKING] The branch-deletion gate still takes an equal tree as landed

**Location:** `internal/fabriccore/removal.go#removalTaskBranch`, with `internal/fabriccore/teardownchild.go:246` and `internal/fabricengine/destroy.go:675` and `:716`

**Issue:** The issue expects that the landing "never deletes the task branch before the beam holds its commit".
`checkUnlandedWork` and `checkUnlandedRemoteTip` are the last guards before the local and the origin delete.
Both pass a branch with commits no other ref holds when `mergeChangesNothing(repo, parent, tip)` is true.
That is the comparison this diff replaces in `parentHoldsTaskWorkAt`, and it is true for the merge in the issue.
The local check also counts the branch's own copy on origin as a holder, so for a pushed branch the origin check is the one that decides.
The normal run no longer reaches teardown before its landing, but any other removal with the origin step does, such as one an operator runs on an unlanded merge task.
It then deletes the only branch that holds the merge.
I traced this by reading and did not run it.
Two lenses raised it, and I found it on my own as well.

### [MEDIUM] A run's own landing can be rejected as an earlier run's

**Location:** `internal/landingshed/finalize_queue.go#ownLandingCommit`

**Issue:** The docstring says an earlier run made the commit "before this task forked", but the code asks whether the task branch holds it now.
A run that lands alone by squash and dies before the hand-off has no `landed` outcome in its queue entry, since only `landPrefix` sets one.
If another run then changes the same lines on the parent, the resumed run reads its work as not held and merges the parent, its own landing included, into its branch.
When the resolution keeps the parent's text, the work reads as held and `landHeld` runs.
The landing is then found, rejected, and replaced by the parent's head, which is the other run's commit.
Before this diff the right commit was reported.
The new unit case cannot show this, since its scripted `IsAncestor` ignores the ref it is asked about.
This too is traced by reading.

### [LOW] The chain's ancestry rule reaches tasks that are no merge task

**Location:** `internal/fabricengine/landingchain.go#BuildLandingChain`

**Issue:** `joinQueue` sets `TrueMerge` for every run when `landing.squash` is off.
Such a task that a hand squash already landed was left out of a batch as held, and now gets a merge commit with no file change.
The change description discloses this, but the issue asks only for merge tasks.
The rule also differs from `parentHoldsTaskWorkAt`, which still judges the same task by its tree.

### [LOW] The change description overstates what teardown reads

**Location:** `_lym/landing/summary.md:18`

**Issue:** Teardown's act rule reads `parentHoldsTaskWorkAt`, but its branch deletion does not.
A reviewer would take the deletion as covered.

### [LOW] The `EmptyDiff` comment no longer matches what is recorded

**Location:** `internal/shedrun/landed.go#LandedCommit`

**Issue:** `landedDiffEmpty` now answers false for a merge task that made a commit, whatever paths changed.
The field's comment still defines it by the changed paths alone.

## Rejected

- `isBeamMergeTask` sits in `fabricengine` and not in `fabriccore`: `parentHoldsTaskWorkAt` is a probe that hands a fact to its callers and to the replay snapshot, not a verb's rule, so `PATTERN-fabric-core` is not broken.
- `fabricengine` recognizes a merge task by slug and origin record while `landingshed` uses the pull request mode: `lym beam merge-parent` files a task that meets both, and I found no state it produces where they disagree.
- A parent pair with no origin record makes `isBeamMergeTask` answer false: the landing then has no parent pair to open, so nothing lands or is reported wrongly.
- `landedDiffEmpty` compares `landing` with a base of the form `<commit>^1`: that base is used only for the run's own landing commit, so the unequal answer is right.
- The new unit case calls the unexported `ownLandingCommit`: the subtest already drives the unexported `landHeld`, and F2 changes the case anyway.
- No test covers `BuildLandingChain` with an equal-tree merge in a batch: a link wrongly left out lands by its own Finalize, so no work is lost.
