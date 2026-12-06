```yaml
lens: code-correctness
outcome: reported
```

**Cases run:**
- `refreshStaleReadings` — `machineDir` fails: returns at once; the judgment reports the error. Correct.
- `refreshStaleReadings` — two accounts: one goroutine each, `Wait` joins. Duplicate account in the list: the record lock's re-check settles it. Correct.
- `refreshStaleReading` — `readCacheRecord` non-decode error: returns, no log; `accountUsage` reports the same read later. Correct.
- `refreshStaleReading` — record missing: `readingStale` true; try mark creates the record with no windows; `takeHubReading` still runs later since `HubReadingTaken` is false. Correct.
- `refreshStaleReading` — no token: Debug log, no try mark, so every judgment re-reads the credentials file. Matches test and doc. Correct.
- `refreshStaleReading` — another hub marked between read and lock: re-check under lock leaves `tried` false; no request. Correct.
- `refreshStaleReading` — request fails / non-200: Warn, `SelfReadAt` stays, no new request within the span. Correct, as documented.
- `refreshStaleReading` — answer `{}` or `null`: `parseUsageAnswer` returns empty record, no error; nothing written; mark stays. Correct.
- `refreshStaleReading` — success: `writeUsage` → `mergeUsage` keeps every other field of stored, `SelfReadAt` included (accountstore.go `mergeUsage`: `merged := stored`). Mark kept. Correct.
- `refreshStaleReading` — success, seven-day reset 1s before stored window's reset: `mergeUsage` drops an earlier-reset window entirely (not even ReadAt moves), so the stored reading stays stale until the next span. See finding 1.
- `readingStale` — record with no windows, `SelfReadAt` 0: true. Window with `ReadAt` 0: counts stale. `SelfReadAt` exactly at cutoff: `>` makes it stale. Correct.
- `accountAccessToken` — darwin: `errNoAccessToken`. File missing: error names path only. Invalid JSON / empty token: `errNoAccessToken` (no file content). Expiry 30s ahead: refused. `expiresAt` 0 / missing: accepted with no expiry check — see finding 3.
- `requestUsageEndpoint` — timeout: 5s context covers dial, headers and the body `ReadAll` (cancel deferred). Correct. Redirect: `http.DefaultClient` follows; Go strips `Authorization` on redirect to a host that is not the same or a subdomain, so no token leak to another host. Correct. Error texts carry URL/status, never the token. Correct. Body > 64 KiB: truncated → decode fails → logged. Correct.
- `parseUsageAnswer` — `"five_hour": null`: nil pointer skipped. `"utilization": null` / `"resets_at": null`: pointer nil, skipped. `resets_at` `"2026-12-06T17:00:00.412895+00:00"`: `time.Time` decodes RFC 3339; `.Unix()` floors to …17:00:00. Correct as a parse; see finding 1 for the merge. Utilization 23.0: scale 0–100 matches `UsedPercentage`. Correct.
- `readWindow` vs the old inline checks — -1, 0, 100, 100.1, NaN, reset exactly at now+length, now+length+1s: identical results to old code (NaN still kept, as before). Correct.
- `parseStatusLine` — iterates the same keys as before. Correct.
- `ReserveAccount`/`ReserveLaunchRoom` — refresh before `updateCacheRecord(ledgerPath…)`; `admitAndReserve` calls `judgeAccountsOver` (no refresh under lock). Correct.
- `writeSettledRow` → `decideRow` → `resolveSetting` → `pickRow` → `judgeAccounts`: refresh (network up to 5s) runs inside `updateAccountFile`'s lock on the hub account file. See finding 2.

**Findings:**

1. LOW, design — `internal/shuttleengine/claudeengine/selfreading.go:358` (`readWindow(window, *reading.Utilization, reading.ResetsAt.Unix(), now)`): the endpoint's fractional reset is floored to whole seconds; if the status line reports the same instant rounded (e.g. 13:00:00 for 12:59:59.747), `mergeUsage` treats the self-taken window as an earlier reset and drops it whole (accountstore.go `mergeUsage`, the case list: an earlier reset matches no case), so for a stale account whose stored seven-day window came from a status line the self-taken reading would never land. Evidence: testdata/usageendpoint/five-hour-not-started.json `"resets_at":"2026-12-09T12:59:59.747607+00:00"` (not on a whole second), and accountstore.go `mergeUsage` keeps the later reset. Caveat: no status-line recording in the package shows how the status line rounds the same reset; test payloads in accountverbs_test.go:45 are hand-built integers, so the mismatch is plausible but unconfirmed.
2. LOW, design — `internal/shuttleengine/claudeengine/pickorder.go:299` (`c.refreshStaleReadings(accounts)` in `judgeAccounts`): on the auto launch path, `writeSettledRow` reaches `judgeAccounts` via `decideRow` → `resolveSetting` → `pickRow` inside `updateAccountFile`'s lock, so endpoint requests (up to `selfReadingTimeout`, 5s) run while the hub's account-file lock is held, stalling every other row write in that hub; only the session-ledger paths were moved outside the lock. Evidence: accountrow.go:119-122 (`updateAccountFile(... c.decideRow(...))`), accountrow.go:201 (`return c.pickRow(...)`), accountrow.go:241 (`c.judgeAccounts(candidates)`).
3. NIT, design — `internal/shuttleengine/claudeengine/selfreading.go:304`: a credentials file with `expiresAt` missing or 0 passes as a valid token with no expiry check; the doc comment says it refuses a token near expiry but is silent on this case. The cost is at most one logged 401 per span (try marked). Evidence: selfreading.go:303-306.

Tool calls:
- One grep of the package's `testdata` and `_test.go` for status-line `resets_at` values — to see whether any recording shows how the status line rounds a reset; my context held only the hand-built test payloads.

No throwaway repository created.
