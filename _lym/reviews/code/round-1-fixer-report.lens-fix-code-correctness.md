```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness lens over the round-1 fix change set.

no findings

What I traced:
- **`runReport` rerun filter:**
  - The first attempt and its rerun share `CallID`, `Tier`, `GuardStep` and `ScopeForm`, on both the local retry and the farm fallback path.
  - A rerun that is refused, build-blocked, abandoned or has no verdict leaves the first attempt counted.
  - A `since` filter cannot drop a rerun while keeping its earlier first attempt.
  - `callID` is set once per execution.
- **`TestGateReport` rows:** they fail without the filter, as the parent's red check showed. A key of only `(callID, tier)` would also fail them, because the guard-step record would be dropped.
- **Spawn test:**
  - The test and its rows run sequentially, and each row lowers the soft limit before its own spawn.
  - The cleanup restores the original limit.
  - Both limit-checking rows that ran locally failed with `limitCoreDumps()` removed.

Tool calls:
- grep for `callID` assignments in `internal/gatecli`: my context did not show where a call's id is set, or whether one id could span several executions.
