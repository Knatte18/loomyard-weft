```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the fix's change set against its siblings.

1. `LOW`: `internal/gitrepo/doc.go:38-44`, the package doc's shared-store paragraph. The fix added the failed-index-build behaviour to the `readGoGit` doc, the PATTERN bullet "A failed index build is never kept" and the change description, but not to this twin. The package doc still says only that each read compares the pack set and rebuilds when it changed. It does not say that a failed build is dropped, that a read needing no index still succeeds, or that a failing read reports the build's error.

2. `LOW`: `internal/gitrepo/gogit.go`, the `readGoGit` doc comment. "Every other error, and a not-found over an unchanged pack set, passes through unchanged." is now followed by "a read that fails reports the index error", which replaces the read's error whatever its kind (`if readErr != nil && syncErr != nil { return zero, syncErr }`). The unqualified "every other error passes through" sentence contradicts the added one. It needs to be scoped to the case where the index was brought level.

Tool calls: one grep over `doc.go`, `gitrepo.go`, `worktree.go`, `gogitcaller_test.go` and `treepack.go` for descriptions of the read helper and shared store, because my context did not hold `doc.go`'s paragraph or the caller test's header. I created no throwaway repositories.
