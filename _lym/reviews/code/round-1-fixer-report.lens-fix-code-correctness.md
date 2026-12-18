```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F1 fix (commit dcf52a4f1).

**MEDIUM** — `tools/tokencount/calibrate.go`, new `treeSizes.IsFile`: it answers false for an executable file, so an executable extensionless target is still counted as a directory.
- **Evidence:** `IsFile` uses `FilesInDirAtRevision`, which keeps only entries with `entry.Mode.IsRegular()` (`internal/gitrepo/blobread.go`). go-git's `IsRegular` is `Regular || Deprecated` and excludes `Executable` (`plumbing/filemode/filemode.go:149-152`).
- **Concrete input:** `tools/x/run` committed with mode 100755. `IsFile` returns false, and `CardTargetDirs` yields the dir `tools/x/run`. `TestFiles` on it returns empty with no error (`ErrDirectoryNotFound` maps to nil), so the parent's test files are missed.
- **Effect:** it disagrees with `diskSizes.IsFile`, which returns true for that file, and with the method's own comment ("reports whether relPath is a file in the tree").
- **Possible fix:** `_, err := t.trees.FileAtRevision(t.rev, relPath); return err == nil`. I did not verify that `FileAtRevision` errors on a directory path.

Nothing else found:
- **`CardTargetDirs` remap and `CardPackages`:** merging a remapped file into its parent's entry gives the same listing result in the cases I traced (Delete, Move source, root file).
- **Callers:** every production caller I traced passes a non-nil `SizeSource`.
- **New assertions:** the parent's run showed all three failing with the code broken.

Extra calls:
1. `grep` for the batch-forming callers and a read of `FilesInDirAtRevision`: neither was in context, and I needed them to check for a nil `SizeSource` and how root and file modes are handled.
2. Read of `dirTreeAtRevision` and go-git's `IsRegular`: not in context, and needed to confirm the executable-file behaviour.

No throwaway repositories created.
