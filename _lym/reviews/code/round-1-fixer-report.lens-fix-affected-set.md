```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: checked whether each set-premised finding's fix covers every member.

- **F11, LOW:** `internal/shuttleengine/claudeengine/doc.go:384` still says "An engine told no board directory passes no `--settings`, so the session takes the worktree's own settings."
  - `OpenLaunch` now passes an inline `--settings` carrying the status line when no board directory is told (`command.go` around lines 513–522).
  - Evidence: grep of `doc.go` for `--settings`. The `OpenLaunch` doc in `command.go` was updated; the package doc was not.
- **F9, LOW:** `internal/shuttleengine/worktree.go:25` documents `AccountDir` as "the hub's machine-local directory for an engine's account file and usage records."
  - Usage records are now machine-wide, and the per-hub directory holds only an older build's records. This is the same stale claim F9 fixed in `fabriclayout.ClaudeAccountsDir`.
  - Evidence: `lymdirs/dirs.go:53` already says "the per-hub usage records an older build wrote".

Checked and covered, no finding:
- **F2:** no `readUsage(` is left anywhere under `internal/shuttleengine` or `internal/claudecli`.
- **F3:** no `hubAccountDirs` is left.
- **F7:** `recordLaunch` has one caller, `accountverbs.go:342`, already moved to the `sampling` argument.
- **F8:** the only `ledgerEntry{` literals in the claudeengine package are `accountverbs.go:338` and the tests, and pruning goes through `lastSeen`.
- **F11:** every `buildOpenCmd` call (`command.go:533`, `534`) and the one `writeOpenFiles` call take the new settings argument. Other `OpenLaunch` callers are tests or other engines.
- **F12:** `statusLineRefreshSeconds` has one use, `settings.go:276`, and that works with a constant.
- **F1:** left unchecked, since it is deferred.

Calls made (2):
1. A grep for the leftovers and callers of F2, F3, F7, F8, F11 and F12. My context held the edits but not a repo-wide caller list.
2. A grep of `doc.go`, the reference doc and `open.go` for statements about settings with no board directory, plus the `AccountDir` doc in `worktree.go`. My context did not hold those files.

No throwaway repositories created.
