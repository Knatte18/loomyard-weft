No findings. My task was to check the F1/F2 change set for stale siblings, docs and cross-references.

- **F2 (`isDir` removal):** `isDir` has no remaining caller in `internal/planparser`. The other `isDir` hits are separate helpers in `codexengine` and `desktoplauncher`.
- **Doc sites:** the drop rule is stated in `targetdirs.go:88-95`, `internal/gatecli/doc.go:220-221` and `_lym/landing/summary.md`, and all three now say the same thing. No other `.go` or `.md` file states the "gone from worktree" rule.
- **Callers:** `CardPackages` has one non-test caller, `internal/gatecli/scope.go:930`, and its signature and contract are unchanged.
- **Tests:** `cardpackages_test.go` is the only test file that names `CardPackages`. The existing "delete and move out of, directory gone" and "move out of, directory stays" rows still hold under `!holdsGoFile`, since `internal/disk/disk.go` is in the fixture.

I created no throwaway repository.

Tool calls made:
1. One `grep` across `.go` and `.md` files for `isDir(`, `removedFrom`, "gone from worktree" and `CardPackages`. My context lacked a repo-wide search for stale mentions and other `isDir` callers.
