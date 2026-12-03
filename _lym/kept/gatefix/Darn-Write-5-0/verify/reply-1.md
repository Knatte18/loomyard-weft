# Gate fixer reply

## Fixed

- Every wrapped or over-long comment line in the report, across `internal/fabriccore`, `internal/fabricengine` and `internal/gitrepo`:
  rewritten as one sentence per line, comments only.
- `TestRemoteRefsLock_FabricengineFetchesWritingTrackingRefsGoThroughGitrepo`, which showed on the first re-run once the comment check passed:
  removed the stale allowlist entry for `internal/fabricengine/recordsprobe.go`.
  Commit `50c24d581` moved that file's raw fetch into `gitrepo`'s `FetchUnderHeldRemoteRefs` with the same arguments,
  so the entry matched nothing.
  No product code changed for it.

## Left

None.

`lym gate test --gate darn-write` passes after both commits, and the worktree is clean.
