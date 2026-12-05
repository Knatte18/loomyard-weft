```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that F1's set of `lymtemp.Remove` sites is covered. The earlier `afterRun` callers are covered.

No findings.

The two `afterRun` calls in `internal/testkit/tmuxkit/tmuxkit.go` (lines 144 and 156) both use `removeRunDirectory`. The other `lymtemp.Remove` callers are helper roles or tools that own no shared cache. The helper roles at `internal/gatecli/test_integration_test.go:189` and `:319` run in child processes with their own run directory, and the shared cache sits in the test binary's directory. So they hold no read-only module directories. The refusal and failure paths at `tmuxkit.go:127` and `:149` run before any server or cache starts.

Docs: no leftover text about `Remove` giving write permission remains in code or in `_lym/landing`.

Calls made:
1. `grep` for `lymtemp.Remove`, `afterRun(` and the doc phrases: to enumerate every remover site and stale mention, which my context lacked.
2. `sed` of `internal/gatecli/test_integration_test.go` lines 175-195 and 305-325: to see which role the two direct `Remove` calls belong to.

No throwaway repositories created.
