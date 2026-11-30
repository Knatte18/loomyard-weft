```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checking the correctness of the code the fix changed.

**1. BLOCKING: a failed prime commit now defers the move permanently**
- **Changed text:** `internal/hubreconcile/beamdefaults.go`, the `f.Status()` dirty check together with `fail`.
- **Defect:** `StageAndCommit` runs `git add` and then `git commit` (`internal/gitrepo/gitrepo.go:141-160`). `commitWeftLocked` does not unstage on failure (`internal/fabricengine/recordsgit.go:248-256`).
- **Case:** the commit fails after the add, for example through a rejecting hook or a missing git identity. `restoreConfig(prior)` restores only the worktree file, so the index keeps the moved content.
- **Result:** on the next walk, `Status()` lists the file as staged. The new check returns `deferred` on every walk, even after the cause is cleared, and the stamp stays stale until someone resets the index by hand.
- **Regression:** before the dirty check, the retry re-added and committed the file.
- **Way forward is misleading:** the log says "commit or discard the changes", but the staged changes are lym's own. A `git checkout` of the file would restore the moved value from the index.
- **A new file** fails the same way: it stays staged as added after `fail` removes it from disk.
- **Test gap:** the `FailedCommit` row holds `index.lock`, so `git add` itself fails and nothing is ever staged. It passes with this defect in place.

**2. MEDIUM: the refused-value way forward cannot be carried out when two values are refused**
- **Changed text:** `internal/dobbyengine/hubdefaults.go`, the `case s.Refused` line of `MoveLine`.
- **Case:** the board holds `autonomy: "true"` and `run_watch: bad`, and the prime sets neither.
- **Set step:** `LoadConfig` reports the first refused key in `TaskSettingKeys` order (`internal/dobbyengine/config.go:222-227`). Setting `autonomy` in the prime changes the error from the `autonomy` one to the `run_watch` one. `newLoadFailure` treats a different error as new (`internal/configcli/configcli.go:310-314`), so the set is refused and rolled back.
- **Unset step:** `lym config beam --layer default --unset autonomy` is refused the same way in `setHubWide`.
- **Result:** the printed steps for the earlier key fail. They work only if the operator handles the later key first, and neither line says so.

I found nothing else in the changed code: the `setKeys` threading, the new `reconcileHubWide` return value and its one caller, the refused-only early return and `DropHubDefaults` all hold.

Tool calls:
1. Grep of `commitWeftLocked` and `StageAndCommit`: my context did not show whether a failed commit leaves the index staged.
