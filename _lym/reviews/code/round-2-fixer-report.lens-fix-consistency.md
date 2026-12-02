```yaml
lens: fix-consistency
outcome: reported
```

No findings blocking. Two LOW items, both stale twins.

**LOW — `weftwiring.go` header, lines 7–8.** It says `weftBranchExists` "read[s] through gitrepo", and its signature now takes a reader. The sentence is stale. The change set did not update it.

**LOW — twins of the changed reads, left as they were.** These reads still go straight to go-git with no non-files fallback. Whether they are in scope is for the fixer to judge.
- `remove.go:886` is the `RefSHA` inside `recordTrailerSHA`. The fix changed the `localBranchExists` call a few lines above it to go through a reader, so the same function now mixes both paths.
- `remove.go:687` is `deleteWarpBranch`'s `BranchExists`.
- `originreconcileended.go:204` is `BranchExists` in the same file as the changed `pairHasLocalPart`.
- `remoteleftover.go:189` is `RefSHA`, in the file where `RecordsBranchLive` was changed.
- `detach.go:79` is `RefSHA`, in the file where `ReadDetachState` was changed.
- `landing.go:128` and `clone.go:297` still call `HeadRef` directly.
- `readHead` and `resolveAddParent` still call `repo.CurrentSHA()` directly (fixer's own note covers `takeoverwrite.go`).

The review's `fix` key names none of these. Under the rubric they are not findings unless the fix made them worse, and it did not.

**Checked and consistent.**
- Every caller of the changed signatures was updated: `inspectPair`, `weftBranchExists`, `localBranchExists`, `readBranchFrom`, `judgeBranch`, `originTargets`, `readTargets`, `readBranches`, `readPairTaskWorktree`, `readPairRecordsWorktree`, `firstLocalPairName`.
- `HeadBranchThroughGit` is in `gitrepoPinnedRunBoundMethods`.
- `refscan.go`'s header line 2 says "upstream and symbolic-ref reads". `HeadBranchThroughGit` is a symbolic-ref read, so it still fits.
- `gitrepo/doc.go` does not name `HeadRef` or `SymbolicRef`.
- No test file references the changed signatures.

Calls made, one line each:
1. `grep` of `HeadRef|SymbolicRef|symbolic-ref` in `gitrepo/doc.go` and `gitrepo.go`, to see whether package docs list the HEAD reads. My context lacked `doc.go`.
2. `grep` of direct `gitrepo.New(...).HeadRef|BranchExists|RefSHA` in `fabricengine`, to find unchanged twins. My context lacked a whole-package search.

No throwaway repositories created.
