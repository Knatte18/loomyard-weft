```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens. I reran the review's set searches (F1, F5, F6) against the changed tree.

**no findings**

- **F1, callers of `updateAccountFile`:** only `writeSettledRow`, `restoreRow`, `DropAccount` and the switch's row write call it. Only `writeSettledRow` reaches `judgeAccounts` under the lock, through `decideRow`, `resolveSetting` and `pickRow`. It now refreshes before the lock.
- **F1, other callers of `writeSettledRow`:** `settleRow` (launch, `SetAccount`) and the renew path at `accountrenew.go:44` also go through `writeSettledRow`, so they get the fix.
- **F1, `decideRow` called outside the lock:** the call at `accountenv.go:345` runs on a plain `readAccountFile`, not under the lock. Its `judgeAccounts` refresh is unlocked, so it is fine.
- **F1, switch path:** `accountswitch.go:86` calls `judgeAccounts` before its `updateAccountFile` at line 105, and the closure there does no judgment. This is the same shape as before the fix and holds no lock across a request.
- **F5, `resets_at` sites:** `parseUsageAnswer` at `selfreading.go:207` is the only place the endpoint's reset becomes a Unix second, and it is now rounded. The only test that pins an endpoint reset is `TestParseUsageAnswer_RecordedAnswers`, and its live row was updated. Both-windows resets have no fractions.
- **F6, window comments:** grep for "status line reports" and "a status line's windows" leaves one hit, `forecast.go:23`, "The usage windows a status line reports, by name." It sits on the window-name constants that `readWindow` and `parseUsageAnswer` also use, so the premise reaches it. It is the same stale phrasing as F6, one more site the review did not name. This is below the rubric's `LOW` bar, so I am noting it and not rating it a finding.

Tool calls (the ones before this report, all read-only):
1. `grep` for callers of `judgeAccounts`, `updateAccountFile`, `refreshStaleReadings`, `decideRow`, `settleRow` and `writeSettledRow` in the package. My context lacked the full set of callers.
2. `grep` for `ResetsAt.Unix/Round` and the status-line phrasing in the package. My context lacked the sibling sites.
3. `sed` of `accountswitch.go` lines 78–125, `accountkeeper.go` lines 75–100 and `accountenv.go` lines 330–350, to check whether each `updateAccountFile` closure or `decideRow` call reaches `judgeAccounts` under a lock.

Throwaway repositories created: none.
