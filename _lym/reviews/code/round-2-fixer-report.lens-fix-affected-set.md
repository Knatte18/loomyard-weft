```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

The only F15 set is the sites that end a wait and so risk dropping it. A grep of non-test code finds three callers of `finishUsageLimitWait`: `endUsageLimitWaitAtTurnStart`, `advanceUsageLimitWait` and `endLoadLimitWait`. All three get the new append-or-end behaviour, because the change is inside `finishUsageLimitWait` itself.

- **Load path:** `endLoadLimitWait` (`loadturn.go:400-404`) adds the waited time to `run.deadlineExcluded`. After the fix the ended interval also sits in `run.state`, so Wait's first `observePause` counts the same span and does not move the deadline back.
- **`HoldAtUsageLimit`:** its `endUsageLimitWait` call at `usagelimitwait.go:271` is outside the set. It works on the record only, with no in-memory run copy, and the review did not name it.
- **Unchecked:** no test drives the load path with a failed begin write. This is a coverage gap the review did not ask for, so it is not a finding.

Tool calls:
1. `grep` for the wait-ending, `usageWait` and `deadlineExcluded` sites across non-test Go code, to enumerate every caller; my context held only the files the fixer read.
