```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1 change set.

Unchecked sets: none. F1 is the only finding the fixer owns, and it is a single guard site, the one in-process write that takes a caller's sha. The only other `os.Rename` writers are the config section and the push queue file, and neither takes a new ref value.

Findings:

- **LOW**: `internal/gitrepo/ownbranch_integration_test.go`, the new all-zero-sha block at the end of `t.Run("GitDirHandleFetchesAndPushesUnderHeldLocks", ...)`.
  The block asserts the in-process tracking-ref guard through `cloneRepo`, a worktree handle, inside a subtest named for the git-dir handle.
  A git-dir handle never writes in process, since `refWriteSettingsInProcess` returns false when `len(r.gitDirArgs) > 0`.
  A reader looking for the null-sha coverage would not look under that name, and narrowing the subtest to the git-dir handle would drop it.
  The block's own comment does say it uses the worktree handle.

The other surroundings agree with the change:

- The doc comment on `updateTrackingRefInProcess` ("written is false ... wherever git could write otherwise") still holds.
- `doc.go:12` and the `PATTERN.md:34` index line ("only where git writes the same bytes") now hold for the null sha too.

Tool calls:

1. One grep and read, covering sibling writers and `validSHA` sites, the head of `ownbranch_integration_test.go`, and the in-process wording in `doc.go` and `PATTERN.md`. My context had none of the other writers, the test file header or those doc lines.
