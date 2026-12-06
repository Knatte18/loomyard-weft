```yaml
lens: fix-code-correctness
outcome: reported
```

Lens: fix-code-correctness, applied to the F8 change in `pickorder.go`, `accountrow.go` and `accountenv.go` and the F9 comment.

**LOW — `launchConfigDir` now refreshes for every setting, not only `auto`** (`accountenv.go`, the added `candidates, _ := letters.hubCandidates(accounts)` and `c.refreshStaleReadings(candidates)`).
- Before the fix, `launchConfigDir` reached `refreshStaleReadings` only through `pickRow` → `judgeAccounts`, so only for an `auto` row that was not served by a reservation.
- Now it runs for every row, including a pinned or fixed-letter row, and sends up to one request per stale hub account (`selfreading.go:51-62`).
- The doc comment on `launchConfigDir` still says "without writing".
  - `refreshStaleReading` writes the usage record: the try mark via `updateCacheRecord` (`selfreading.go:80-85`) and the reading via `writeUsage` (`selfreading.go:106`).
  - It did so before the fix too, for an `auto` row, so the comment was already inexact.
- The fix text asked for this change, so the code matches the review. The comment is now inexact for more cases.
- The review's cost estimate (at most one request per stale account per ten minutes) still holds, because of the try mark.

**Checked, no defect:**
- **`judgeStoredAccounts` split:** the body moved unchanged. `judgeAccounts` still refreshes and then delegates, so the other callers (`accountswitch.go:86`, `accountadmit.go:32` and `:49`, `accountverbs.go:112`, `:172` and `:286`, `accountenv.go:217`) behave as before.
- **`pickRow`:** `pickRow` is reached only from `resolveSetting`, which `decideRow` calls. `decideRow` has two callers: `writeSettledRow`, which refreshes before its lock, and `launchConfigDir`, which now refreshes. No path reaches `pickRow` unrefreshed.
- **Lock claim:** inside the `updateAccountFile` closure `pickRow` now calls `judgeStoredAccounts`. That path calls `judgeAccountsOver` and `readCacheRecord`, with no request, so the new comment "no request runs there" holds.
- **Error paths:** if `machineDir` fails, `refreshStaleReadings` returns silently and `judgeStoredAccounts` reports the error, as the old `judgeAccounts` did.
- **Tests:** the fix adds none, and F8 is not a coverage gap, so no red-check is owed.
- **F9:** it is a comment only.

Throwaway repositories created: none.

Tool calls:
1. Read `refreshStaleReadings` and `refreshStaleReading` in `selfreading.go`, and found the `launchConfigDir` callers, because my context lacked what the refresh does and writes.
