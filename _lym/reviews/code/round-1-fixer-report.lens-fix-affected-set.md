```yaml
lens: fix-affected-set
outcome: reported
```

No findings. My task was to check whether the F1 fix covers every member of the set of lym-state directories the worktree-clean check should exempt.

- **Exempt list:** `runStateExemptRels` in `internal/preflight/preflight.go` now holds the runs root, usage, kept, the friction directory and the friction archives. This was the only site the review named, and the fix covers it.
- **Other sites that name the usage directory without the kept one:**
  - `internal/loomcli/driftwiring.go:395` is the drift capture. The review's `## Rejected` section already ruled on it, so I did not reopen it.
  - `internal/loomcli/sharedbootstrap.go:203` appends the usage directory to the bootstrap seed commit, which runs before any kept file exists. The kept directory has nothing to add there.
- **Status-commit paths:** `internal/loomcli/wiring.go:130-133` already carries both directories.
- **Test coverage:** `TestCheckResolved_LymOwnStateIsExempt` now writes a kept file, and the fixer's red-check made it fail with the line removed.

No throwaway repositories created.

Tool calls:
1. `grep UsageDirRel` with context in `internal/loomcli/sharedbootstrap.go`. Its context was missing because the earlier grep showed only the matching line.
