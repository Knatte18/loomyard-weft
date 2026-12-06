```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Searched the repo for the stale phrasing behind F3 and for every user of the lock and previous-server names behind F4. Run once over the Go and markdown files outside tests and the run's own records.

- **F3:** the only remaining "no installed one passes its probe" wording is `internal/gatecli/pair.go:711`, which is the intended second header line. `docs/gate-farm.md:69` already describes the new install order.
- **F4:** the other users of `FarmPreviousServerName` and `FarmServerLockName` are `internal/farmserve/update.go` (lines 371, 401, 483) and `internal/farmserve/serve.go:214`. They are code uses with no doc comment that repeats the old description. Both `internal/lymdirs/dirs.go` comments are updated.

No throwaway repositories created.

Tool calls (1 of 6):
1. `grep` across the repo for the old wording and the two constant names, because my context held no search of the other sites.
