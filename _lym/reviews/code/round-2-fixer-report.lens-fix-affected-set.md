```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Set checked: the loosened checks and every claim that rows pin them.
- **Budget-only bisection prefix and first-gate memory-pressure stop:** both are driven live again as phases of `TestFinalizeQueue_BisectsAFailedBatch`. The summary bullet claiming `judgeBatchGate` and `stepAfterBisection` rows pin them is removed.
- **`PushNow` check:** the assertion moved to the first landing step, and the summary bullet is removed.
- **Reed-session resume check:** left loosened on purpose, as the review's fix allows. Its summary bullet stays, so the summary and the code agree.
- **Stale claims:** the search for the "pinned by `judgeBatchGate`" and "already set by an earlier landing" wording found no remaining claim in `_lym`, `docs` or `internal`. It matched only the two review files, which are the reviewer's records.
- **Commit trailer:** the c6838c6ac trailer still carries the old claim. Rewriting history is not allowed, so a later commit cannot change it.

Tool calls (1):
1. `grep` across `_lym`, `docs` and `internal` for the stale claims, because my context held no search of those paths.

No throwaway repositories created.
