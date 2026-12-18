```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the F4 code change (`HubOfClaudeAccountsDir`, `hubNameOfAccountDir`) for correctness.

Trace with accountDir = `/h/models-LYMHUB/_bolt/.lym/claude`:
- `HubOfClaudeAccountsDir` takes `Dir` three times: `/h/models-LYMHUB/_bolt/.lym`, then `/h/models-LYMHUB/_bolt`, then `/h/models-LYMHUB`. This is the hub, the inverse of `ClaudeAccountsDir` (`HubScratchDir` → `BoltDir` → hub).
- `hubName` returns `filepath.Base`, which is `models-LYMHUB`. This matches the old behaviour, since the three `Dir` steps are unchanged.
- An empty `accountDir` returns "" from the new function, and `hubName("")` returns "". The old empty-string guard is therefore kept.

Imports and callers:
- `filepath` is still used in `forecast.go` by `hubName`, so the import is not dead.
- `fabriclayout` is a leaf package, and `claudeengine` already imports it in `machineusage.go`, so the new import creates no cycle.
- The only caller of `hubNameOfAccountDir` is `forecast.go:212`, and its signature is unchanged.
- `go vet` and the gate passed in the parent's session.
- The fix added no test, and `forecast_test.go` already builds its input through `ClaudeAccountsDir`, which covers the inverse. The new exported function has no direct test, but test economy allows that.

no findings

Tool calls made: none; my context already held every changed file.
