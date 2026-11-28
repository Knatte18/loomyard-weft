```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness lens over the F28, F29 and F30 changes.

no findings

Traced:
- **F28:** the field names `query.js` emits match the key paths the recorded query lines yield. A renamed field that `JSON.stringify` drops shows up as a missing path. The empty-string fallback for `output` is caught by the added `w.Output != ""`. The `kscreen` check fails on a missing `name`, `enabled` or `priority`. This test is tier3, so it was compiled and not run, and I did not run it against a live session.
- **F29:** the second `Apply` reaches `unload`, and each `isScriptLoaded` call ends on the 20 ms per-call timeout. The fake clock bounds the loop at a few reads, well inside the outer real-time context. The `LeftoverScriptError` unwraps to `context.DeadlineExceeded`. `hangState` is written while no other goroutine reads it.
- **F30:** `lymcwd.Getwd` only wraps `os.Getwd`, and the dropped `os` import has no other use, since the tier0 gate compiled and passed.

Further tool calls: none.
