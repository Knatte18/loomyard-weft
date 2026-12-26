```yaml
lens: fix-code-correctness
outcome: reported
```

Checked the fix's changed code for correctness. One finding.

**LOW** — `internal/fabricengine/secretfiles.go`, `committedKeys.keysAround` (the new `repo.FileAtRevision` call)

The secret check now reads files through go-git, so a push can be refused in a repository that go-git cannot open.

- Before the fix, `secretCommits` read a push's commits through the git CLI alone (`AddedTexts`, `AddedPaths`).
- `FileAtRevision` goes through `readGoGit` (`gogit.go:453`), which returns the open error and has no CLI fallback. The package doc (`internal/gitrepo/doc.go`) says `extensions.worktreeConfig` makes go-git refuse to open, and `git sparse-checkout` sets that extension.
- `HoldsKeyLines` is true for ordinary added code, not only key bodies, such as a few adjacent lines of quoted identifiers like the list in `cmd/lym/gitrepoboundary_test.go`.
- Concrete case: `lym fabric git-push` in a repository outside a hub with sparse checkout, where a commit adds such a list. The check errors and the push never runs, and a session has no raw push to fall back on.
- A SHA-256 repository would likely hit the same path. I did not verify that.

No other wrong result or broken caller found. The new tests for F1, F2, F3, F4, F7, F10, F12 and F14 failed with their covered code broken in the parent's red checks.

I created no throwaway repositories.

Tool calls:
- One `grep` for `readGoGit`, `validSHA`, `treeForRev` and the go-git version: my context did not show whether `readGoGit` falls back to git.
