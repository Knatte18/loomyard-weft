```yaml
lens: fix-consistency
outcome: reported
```

Lens fix-consistency: check that the F1 change set agrees with its surroundings.

**Finding 1, LOW.** The tmuxkit package doc (`internal/testkit/tmuxkit/tmuxkit.go:37-38`) still reads "On every platform it then removes the directory, Windows included." It does not mention that `removeRunDirectory` first gives every directory owner write permission. This is a gap in the doc, not a contradiction, because the new helper's own doc comment states the behaviour. The old `lymtemp` doc line is gone, so the package doc is now the only place a reader would look. Adding one sentence there would close it.

**Checked, no finding:**
- **Other `lymtemp.Remove()` callers:** none needs the permission change.
  - The gatecli helper roles at `internal/gatecli/test_integration_test.go:189` and `:319` run as separate processes. `TestMain` calls `os.Exit(role())` before `tmuxkit.Main`, so they never hold the shared module cache.
  - `tmuxkit.go:127` (refused re-exec) and `:149` (socket-path failure) happen before any test runs, so the run directory holds no read-only module directories.
  - The other `TestMain` files and the `cmd/` and `tools/` callers do not use the shared farm caches.
- **`lymtemp` revert:** `run.go` is back to `os.RemoveAll(u.dir)`, and `removeTreeMakingWritable` is still used by `Root.Sweep` at `root.go:58`, so it is not dead code. The `doc.go` line is removed, and the doc's remaining sentence about the sweep's permission pass still holds.
- **`summary.md`:** the What-changes bullet, Blast radius (`farmserve`) and Merge danger are consistent. The Design decisions, Timing and To check sections never mentioned `lymtemp`. `validate-description` passed.
- **`afterRun`:** the `remove` parameter is `func() error`, and `removeRunDirectory` matches it at both call sites (Windows and non-Windows).
- **Unused import:** the new `io/fs` import in `tmuxkit.go` is used by `removeRunDirectory`.

Throwaway repositories created: none.

Further tool calls (3):
1. `grep` for `lymtemp.Remove()` callers, `lymtemp`/`Remove` mentions in `summary.md`, and `tmuxkit.Main`/`TestMain` in the gatecli tests. My context lacked the full set of callers.
2. `sed` on `test_integration_test.go:180-192` and `:312-321`, plus `testmain_test.go:48-62`. My context lacked the gatecli helper-role code.
3. No further calls.
