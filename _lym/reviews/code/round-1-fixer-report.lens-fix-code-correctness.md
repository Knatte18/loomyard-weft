```yaml
lens: fix-code-correctness
outcome: reported
```

Task: self-check of the fixer's change set through the fix-code-correctness lens (code the fix changed, its callers, and its tests).

**MEDIUM** — `internal/beamcli/autonomytoggle.go` `stepAutonomy`, the F9 lock path: the lock sits at the worktree root, which in a subdirectory-anchored hub appears to be an unignored directory in the warp worktree.
- The fix calls `lock.TrackedLockPath(location.WorktreePath(), autonomyStepLockName)` and `os.MkdirAll`s its directory, giving `&lt;worktree&gt;/.lym/locks/autonomy-step.lock`.
- Warp exclude lines are root-anchored at the anchor subpath. `fabriccore.ExcludePattern` returns `/&lt;anchorRel&gt;/&lt;name&gt;`, "so a bare name would" not match at any depth, and `AnchoredDirExclude` does the same.
- With anchor `sub`, a root-level `.lym/` matches no such line, so the first click would leave an untracked file that `git add -A` can stage.
- `PATTERN-lym-files` places `.lym` as a sibling of `_lym` "under `AnchorPath()`". The other per-worktree caller passes the anchor: `burlerengine/parentreview.go:160`, `lock.TrackedLockPath(anchorPath, …)`.
- Passing `location.AnchorPath()` avoids it.
- The new test uses `Anchor: "."`, where both paths coincide, so it cannot catch this.
- I did not reproduce it on a subdirectory-anchored hub, and found no exclude line covering a root `.lym` there within my call cap.

No other findings. I traced these by reading, without running tests:
- The click line's `cd … || exit 0`.
- The post-write re-read against a local override. The override half of the new test would fail if the re-read were removed, since the local value differs from the next level.
- `AutonomyQuietly` and the bar's silent failure.
- `planSessionNameChecks`, `parseFollowPanes`/`followTargetWindow` and `clientsAtAnotherSize` against the loops they replaced.
- The moved and restored tests.

Throwaway repositories created: none.

Tool calls:
1. Grepped `TrackedLockPath(` callers, this repository's `info/exclude` and fabric's `.lym` exclude seeding. My context lacked other callers and the exclude rules.
2. Read the `--layer`/`--unset` dispatch in `internal/configcli/configcli.go`, to check the command the F8 error names. My context held only grep lines.
3. Read `internal/hubgeom/autonomy.go` whole and grepped for warnings in the task-setting chain. My context held only the edit hunks.
4. Grepped fabric for `.lym` and lock-directory exclude handling under an anchor. My context lacked it.
5. Read `fabriccore/excludelines.go` (`ExcludePattern`, `AnchoredDirExclude`), `scratchlink.go` and `burlerengine/parentreview.go`'s lock path. My context lacked them.
