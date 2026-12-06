```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the code correctness of the F1, F5, F6 and F7 fix commits.

**Findings**

1. **LOW**: `writeSettledRow` (`accountrow.go`), the added `c.refreshStaleReadings(candidates)`.
   - **Summary:** The refresh now runs for every caller of `writeSettledRow`, whatever the setting. `SetAccount` with a fixed letter, and any launch whose row settles from a letter, resolve no `auto` pick, so no judgment follows. They now spend up to five seconds per stale hub account on network requests, which only a judgment needed before.
   - **Evidence:** `SetAccount` calls `settleRow(rowPin, func(string) (string, error) { return value, nil }, …)`, which reaches `writeSettledRow`. `resolveSetting` returns before `pickRow` for a non-auto choice, so `judgeAccounts` is never reached. The review flagged this as unverified ("refreshing unconditionally costs at most one request per stale account per span"), so it is accepted cost, not a defect.

2. **LOW**: The new `writeSettledRow` doc sentence says "so no request runs under it".
   - **Summary:** The claim holds only when the first refresh's try-stamp succeeded.
   - **Evidence:** In `refreshStaleReading`, a failed `updateCacheRecord` for the stamp logs a Warn and returns without marking. The `judgeAccounts` call inside the account-file lock then finds the record still stale and retries, so a request can run under the lock. This needs a failed record write, which is rare.

3. **LOW**: `selfreading_test.go:34`, the unchanged comment "the rebuilt answer's resets with their fractions dropped".
   - **Summary:** `parseUsageAnswer` now rounds instead of dropping the fraction.
   - **Evidence:** The values still pass, so those resets carry no fraction of 0.5 or more. The "dropped" wording is now loosely inaccurate.

**Checked, no finding**
- **F5 code:** `Round(time.Second)` of 12:59:59.747 gives 13:00:00, which is 1796821200 (1796821199 + 1), matching the new test row.
- **F5 red-check:** The test fails with the rounding removed, as the fixer's own run showed.
- **F5 merge:** `mergeUsage` keeps `SelfReadAt` (`merged := stored`), so the stamp survives a self-taken write and the second refresh sends nothing after a success.
- **F1 flow:** On the success path, `pickRow`'s second `refreshStaleReadings` finds `SelfReadAt > cutoff` and sends nothing.
- **F1 token path:** With no token, neither refresh requests.
- **F6, F7:** Comment-only changes, and `lint-comments` passed.

**Tool calls**
1. Grep of `SelfReadAt` and `writeUsage` in the package: to check whether a merged write keeps the stamp, which my context lacked.
2. `mergeUsage` source: to confirm that it carries every field of the stored record except the windows.

I created no throwaway repositories.
