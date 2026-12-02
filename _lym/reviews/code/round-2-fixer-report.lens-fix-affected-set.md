```yaml
lens: fix-affected-set
outcome: reported
```

No MEDIUM or BLOCKING findings. Two LOW findings; both are sites the fix named but missed.

Unchecked list: none. F1 is the only finding. I reran its own search: every direct `HeadRef`, `BranchExists`, `RefSHA`, `CurrentSHA` and `Upstream` call in non-test `internal/fabricengine`.

1. **LOW: `originreconcileended.go:204`**
   - Changed text: `pairHasLocalPart`, in the same file as the fixed `originreconcileended.go:112` call.
   - Issue: a sibling read still uses `gitrepo.New(failure.RepoPath).BranchExists(failure.Branch)`. It is an origin-reconcile field read of a moved verb, not on the review's list.
   - Evidence: it is the only direct `BranchExists` left in the origin-reconcile files. It bypasses the reader and has no non-files fallback.

2. **LOW: `remoteleftover.go:189` and `originreads.go:60,180`**
   - Changed text: `remoteleftover.go` has the fixed line 89 in the same file. `originreads.go` has `RefSHA` reads of `originRefPrefix` tracking refs, the same kind of read as the `originTargets` tracking read the fix moved.
   - Issue: all three are direct `gitrepo.New(...).RefSHA` or `repo.RefSHA` calls that bypass the reader.
   - Evidence: `remoteleftover.go:189` reads `refs/heads/<weftBranch>`, the same ref `weftBranchExists` now reads through the reader. `originreads.go:60` and `:180` read the tracking refs.

Not findings, stated for the parent:
- **Sites the review named but the fix left alone:** `takeoverwrite.go:340` and the `add.go:587` and `addparent.go:63` `CurrentSHA` reads. The review put the `takeoverwrite.go:340` fallback in doubt.
- **Other sites that still bypass the reader, outside F1's named verbs:** `remove.go:595`, `remove.go:687`, `remove.go:886`, `cleanup.go:324`, `mergeguards.go:117`, `landing.go:128`, `detach.go:79`, `clone.go:297`, `boardweft.go:27` and `parenttips.go:46`. Their verbs are not the F1-named moved verbs, so I did not rate them.
- **`go-git` side of `CurrentSHA`:** it fails on non-files storage, so these reads fail rather than return a wrong answer.

Throwaway repositories created: none.

Tool calls:
1. `grep` for direct `HeadRef`, `BranchExists`, `RefSHA`, `CurrentSHA` and `Upstream` calls in non-test `internal/fabricengine`. My context holds only the files the fixer read, not the whole package's call sites.
