```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I looked for what the diff's changes force outside the lines it touches.

**Affected set, per change**

1. The slug form (`MergeTaskSuffix`, `IsMergeTaskSlug`) moves from `darnengine` to `fabriclayout`.
   - Callers `beamcli/mergeparent.go`, `hubgeom/tasksetting.go`, `darnengine/mergetask.go` and the `beamcli` test: covered.
   - `beamcli/pr.go` and `land.go` go through `openMergeTask`: covered.
   - `darnengine/doc.go:11` names only `IsMergeTaskWriter`, which stays: still right.
   - `fabriclayout/doc.go` ("names, path constants and pure path functions") and the leaf-package import set (only `regexp` added): still right.
   - No markdown names the old symbols.

2. `parentHoldsTaskWorkAt` judges a beam's merge task by ancestry.
   - Readers through `ParentHoldsTaskWork`, `OriginParentHoldsTaskWork` or `readFinalizeParent` all inherit the rule: `landingdeps.go`, `prepush.go`, `runread.go`, `cancelcmd.go`, `wire.go`, `parentseams.go`, and every `landingshed` held check.
   - `FindLanding` tests ancestry first: right for a landed merge task.
   - The branch-deletion gate asks the same question with its own tree comparison and is **not covered** (finding 1).
     It is `mergeChangesNothing`, called from `checkUnlandedRemoteTip` and `checkUnlandedWork`.
   - `Deps.ParentHoldsTaskWork`, `landingshed/doc.go` and `PATTERN-landing.md`: updated.

3. `BuildLandingChain` applies ancestry to `TrueMerge` links.
   - Its one production caller (`landingdeps.go`, then `leadBatch`) and the chain fates: covered.
   - Its own doc comment: updated.

4. `ownLandingCommit` rejects a commit the task branch holds.
   - Its caller `landHeld`, then `ownCommitToSettle` and `settleLanding`: they take the fallback as before.
   - `landingshed/doc.go`: updated.

5. `landedDiffEmpty` answers false for a merge task that made a commit.
   - The notice in `dobbyengine/landnotice.go` prints "landed as": right.
   - The `shedrun.LandedCommit.EmptyDiff` field comment is **not covered** (finding 2).

6. Rule documents.
   - `PATTERN-landing.md` carries the new rule. No PATTERN changes are declared, so none are missing.
   - No stencil describes the changed rules.
   - No commit carries a departure trailer.

**Findings**

1. **BLOCKING, design.** Location: `internal/fabricengine/destroy.go:675` and `:716`, with `internal/fabricengine/dirtiness.go:54`.
   - Summary: the gate that decides whether a task branch may be deleted still treats an equal tree as landed, so it still lets a merge task's branch go while the beam lacks its commit.
   - Evidence:
     - `checkUnlandedRemoteTip` returns nil when `mergeChangesNothing(repo, parent, tip)` holds, and `checkUnlandedWork` does the same for the local branch.
     - Landing teardown sends both deletes through this gate: `internal/fabriccore/removal.go:349` (local) and `internal/fabriccore/teardownchild.go:246` (origin).
     - `checkUnlandedWork` also counts the branch's own origin copy as a holder. A pushed branch therefore passes locally without the tree check, and the origin check is then the last guard.
   - Why it matters: the issue asks that the task branch is never deleted before the beam holds its commit. The diff fixes the landing that led there, but any removal that reaches this gate with an unlanded equal-tree merge still deletes the only copy.
   - The change description says teardown reads "this one answer", which is not true of this gate.
   - Fix: have the gate require ancestry for a beam's merge task, with the merge-task fact set by the core on the delete action. Extend an existing removal test with the equal-tree case.

2. **LOW, consistency.** Location: `internal/shedrun/landed.go`, the comment on `LandedCommit.EmptyDiff`.
   - Summary: the comment says the field "reports that the landing changed no code path on the parent branch, so none of the run's work reached it". A merge task's landing that changes no path is now recorded with the field false.
   - Evidence: `internal/landingshed/finalize_record.go`, the added `mergeIn && landing != base` branch, and the new `parentpush_integration_test.go` assertion that wants `EmptyDiff` unset for such a landing.
   - Fix: say in the field comment that a landing whose work is the merged history itself is not empty.

**Tool calls**

1. A search of docs, stencils and package docs for the moved symbols and the "holds the work" and "empty diff" wording, plus `darnengine/doc.go` and `fabriclayout/doc.go`. My context held neither package doc nor a repository-wide text search.
2. A search of five pattern background files and the tests for the deletion gate's landed check, plus the `Remove` doc comments. My context held the gate's code but not its rule text or tests.

I created no throwaway repository.
