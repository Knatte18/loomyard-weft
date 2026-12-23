```yaml
lens: code-correctness
outcome: reported
```

Task: run each changed function and branch with concrete inputs (code-correctness lens).

**Cases run**

| Function or branch | Case | Result |
|---|---|---|
| `IsMergeTaskSlug` | `""`, `-merge-in`, `b-merge-in-2`, `b-merge-in-x` | correct |
| `isBeamMergeTask` | slug without the suffix; empty `ParentWorktree` | false, correct |
| `isBeamMergeTask` | parent record absent | false, so the tree rule applies; the landing then fails to open the parent pair, so nothing is lost there |
| `isBeamMergeTask` | parent record unreadable | error returned and wrapped; the landing halts, correct |
| `parentHoldsTaskWorkAt` | equal-tree merge, beam lacks the task head | false, correct |
| `parentHoldsTaskWorkAt` | after landing | true, correct |
| `parentHoldsTaskWorkAt` | task with no commit of its own | true, correct |
| `parentHoldsTaskWorkAt` | origin parent ref missing | false before the new branch, correct |
| `parentHoldsTaskWorkAt` | detach marker stands | the marked branch's tip is tested, correct |
| `BuildLandingChain` | no links | empty result, correct |
| `BuildLandingChain` | TrueMerge link with an equal tree | writes a commit with parents `previous` and the task head, correct |
| `BuildLandingChain` | TrueMerge link, head already an ancestor | held, correct |
| `BuildLandingChain` | TrueMerge link that conflicts | conflicted, correct |
| `BuildLandingChain` | `IsAncestor` fails | error names the link, correct |
| Lone landing of an equal-tree merge | `--no-ff --no-commit` leaves `MERGE_HEAD` | `MergeStaged`, so a two-parent commit is made, correct |
| `landsMergeIn` | nil seam, read error, `merge-in` | correct; both callers check the error |
| `joinQueue` | mode read fails | ends the call as before, correct |
| `ownLandingCommit` | landed queue outcome on the parent | returned first, correct |
| `ownLandingCommit` | earlier run's landing, held since the fork | parent's head and false, correct |
| `ownLandingCommit` | `IsAncestor` fails | error returned, correct |
| `ownLandingCommit` | the run's own squash landing, later merged back into the task branch | **wrong**, finding 1 |
| `landedDiffEmpty` | empty base; failed path read; failed mode read | false, the failures logged, correct |
| `landedDiffEmpty` | merge task, `landing == base` | true, correct |
| `landedDiffEmpty` | merge task, base `<commit>^1` from `landHeld` | false; a commit was made, so correct |
| `IsMergeTaskWriter`, `openMergeTask`, `freeMergeTaskSlug`, hubgeom's `MergeTask` | moved symbol only | unchanged, correct |

**Findings**

1. **MEDIUM, design**, `internal/landingshed/finalize_queue.go` (`ownLandingCommit`, the `earlier` test).
   - **Summary:** A run's own squash landing is rejected as an earlier run's once the task branch has merged the parent back in. The landing is then reported as the parent's current head, which can be another run's commit.
   - **Steps:**
     1. Run A lands alone by squash as L and dies before `pushParent` finishes. A lone landing sets no `landed` outcome, since `SetLanded` is called only in `landPrefix`.
     2. Run B lands a change to the same lines.
     3. A resumes. `landedOnParent` is false, and `HoldsWork` is false because the merge conflicts. `mergeUnlocked` therefore merges the parent, L included, into A's branch.
     4. If the resolution keeps the parent's text, `parentHoldsWork` is now true and `landHeld` runs.
     5. `NewestLanding` finds L, but the task branch now holds L, so it is dropped. The function returns B's commit and false.
   - **Effect:** `recordLanding` and `pushParent` get B's commit as A's landing. Before the diff they got L. The index row can still be right, since `settleLanding("")` searches with `FindLanding`.
   - **Why:** The test asks whether the task branch holds the commit now. The docstring's claim is that it held it "before this task forked".
   - **Fix direction:** Test against the task's fork point or its kept pre-merge tip, not the current branch tip.
   - **Evidence:** `internal/landingshed/finalize_queue.go:269-283` and `:223-246`; `internal/landingshed/finalize.go:440-500` (`mergeUnlocked`); `internal/landingshed/finalize_batch.go:963` (the only `SetLanded` call). I traced this by reading; I did not run it.

Outside my lens: the branch-deletion gate (`mergeChangesNothing`, `internal/fabricengine/destroy.go:675` and `:716`) still judges by tree.

**Tool calls**
- `gitrepo` `IsAncestor`, `mergeWithoutCommit` and fabriccore's `MergeVerdict`: my context lacked how a merge that changes no file is classified.
- `runMergeStart`, `MergeRecord`'s outcome methods and `mergeParent`'s body: my context lacked the commit step and what the merge-in writes to the task branch.

I created no throwaway repository.
