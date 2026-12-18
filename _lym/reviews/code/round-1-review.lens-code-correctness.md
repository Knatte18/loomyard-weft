```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff's changed code for correctness under the code-correctness lens.

**Cases run, per function or branch:**

- **`refsWithoutLockFiles.ReadDir`, inner `ReadDir` fails.**
  - Case: `refs/heads/gone`, removed while go-git walks it.
  - It returns `nil` and the error unchanged, so go-git's `os.IsNotExist` race check in `walkReferencesTree` still matches.
  - Correct.
- **Path outside refs.**
  - Cases: `objects/pack`, `logs`, `refsx` and `""`. None equals `refs` or starts with `refs/`, so the entries return unfiltered. `refsx` is not caught by the prefix check.
  - Correct.
- **Path `refs`.**
  - Case: the top level of the walk, built by `d.fs.Join("refs")`.
  - The filter runs, and a top-level `refs/foo.lock` would be dropped.
  - Correct.
- **Nested path on Windows.**
  - Case: `refs\heads\pair`. osfs `Join` uses `filepath.Join`; `filepath.ToSlash` turns it into `refs/heads/pair`, so the filter applies.
  - `dotgit` always builds the path with `Join` of clean parts, so a path with `./` or a trailing slash never arrives.
  - Correct.
- **Lock-file filter.**
  - Case: entries `[pair/ (dir), side, side.lock (file, sha), z.lock (file, empty)]` → `[pair, side]`.
  - A directory is kept even when its name ends in `.lock`. No valid ref has a component ending in `.lock`, and git never creates such a directory, so nothing real is affected.
  - Correct.
- **Empty listing.**
  - Case: `entries` empty → `kept` is an empty slice.
  - Correct.
- **Filtering in place with `entries[:0]`.**
  - The slice is a fresh return from osfs `ReadDir` that nothing else keeps, and `kept` never runs ahead of the read index.
  - Correct.
- **Linked worktree.**
  - Case: `RepositoryFilesystem` sends `refs/...` to the common dir and `refs/bisect` to the worktree's git dir. The wrapper sits above that routing and matches on the path alone, so both are filtered.
  - Correct.
- **Methods the embedding promotes or hides.**
  - Every `billy.Filesystem` method is promoted.
  - `RepositoryFilesystem` implements neither `billy.Chmod` nor `Capable`, so the assertion in `writers_unix.go:11` and `billy.Capabilities` behave as before.
  - `Chroot` returns the unwrapped filesystem. The only `dotgit` use is `Module` (`modules/&lt;name&gt;`, `dotgit.go:1147`), never `refs`, so no listing escapes the filter.
  - `checkoutStorage.Config` and `worktree.go:88` read through the promoted `Open`.
  - Correct.
- **Remaining source of an empty ref (`ErrEmptyRefFile`) on a real ref.**
  - git renames the lock file over the ref, so a real ref file is never empty.
  - go-git's in-place truncate (`checkReferenceAndTruncate`, `dotgit.go`) is the one writer that leaves a real ref empty. No production code in `internal` or `cmd` writes a ref through go-git (grep for `SetReference`, `RemoveReference`, `CheckAndSetReference` and `.SetRef(` found nothing).
  - Correct.
- **Direct ref read (`Ref(name)`).**
  - It reads the named file by path, never lists, so lock files cannot affect it.
  - Correct.
- **Test, `BranchRefs` step.**
  - Each step runs under `t.Run` (`reportreads_integration_test.go:331`), so `t.Cleanup` removes the lock files when the step ends, before the `Log` step.
  - go 1.26 gives each loop iteration its own `path`, so each cleanup removes its own file.
  - `refs/heads/pair/` exists because `git branch pair/x` created it.
  - Without the fix, the empty `z.lock` fails `BranchRefs` with `ErrEmptyRefFile`, and `side.lock` would add a fifth branch and trip the length check. The test therefore fails on the old code through both lock files.
  - Correct.

Findings: none.

Throwaway repositories created: none.

Tool calls:
1. `reportreads_integration_test.go` lines 330–333, to see how the steps run (`t.Run`), which decides when `t.Cleanup` fires. My context held the file only through line 200.
2. go-git `dotgit.go` 1140–1150, to see what `d.fs.Chroot` chroots into. My context had only the grep line naming the call.
