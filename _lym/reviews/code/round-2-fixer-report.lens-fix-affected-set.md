```yaml
lens: fix-affected-set
outcome: reported
```

Unchecked finding: F1. It is deferred, and its set (the three non-farm integration files) needs a rewrite the fixer did not make.

F2 has one set, the two corrupt token values (`"11"` and `strings.Repeat("zz", 32)`). Both are in the restored loop in `TestFarmListenAuthenticatesTheFarm`. I grepped `_lym/landing`, `docs` and `internal/gatecli` for other mentions of corrupt-token refusals or `TestEnsureFarmToken`. The only hit is the test definition at `internal/gatecli/farm_test.go:33`. No remaining text says the refusals were dropped.

no findings

Tool calls:
1. grep for "corrupt token" and `TestEnsureFarmToken` across `_lym/landing`, `docs` and `internal/gatecli`. My context did not hold any search of those paths for stale statements.
