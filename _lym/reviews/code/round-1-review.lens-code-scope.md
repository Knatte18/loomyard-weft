```yaml
lens: code-scope
outcome: reported
```

**Per decision (the record is the answer key alone; the Goal holds the board entry; no `Added after Discussion` entries):**
- G1 "lym takes an account's usage reading itself when admission needs a fresh one" — built by C1, C3.
- G2 "through Claude's account usage endpoint with the account's own login" — built by C2.
- G3 "weigh the endpoint's stability and how the login is reached before building it" — built by C2's choices (no token renewal, darwin keychain left alone, every failure leaves the stored reading) and documented in C6 (doc.go lines) and the change description's "Weighing the endpoint" / "No setting to switch it off".

**Per change:**
- C1 — stale-reading refresh before every judgment: `selfreading.go` `refreshStaleReadings`/`refreshStaleReading`/`readingStale`, calls in `judgeAccounts` (pickorder.go:299), `ReserveAccount` (accountreserve.go:52), `ReserveLaunchRoom` (launchroom.go:91) → G1. `judgeAccounts` also sits behind read-only views (`AccountOverview`, `AccountOrder`, `launchConfigDir`), so they refresh too; the entry says "admission", but every picker and view judges through that one choke point and a pick order is an admission judgment, so forced by G1, not added scope.
- C2 — endpoint boundary: `accountAccessToken`, `requestUsageEndpoint`, `parseUsageAnswer`, constants (selfreading.go) → G2, G3.
- C3 — `usageRecord.SelfReadAt` (accountstore.go:44-46) → forced by C1 (try mark so hubs don't duplicate and a failed request isn't retried within the span) → G1.
- C4 — `readWindow` extracted from `parseStatusLine` (accountverbs.go:427-450) → forced by C2 (`parseUsageAnswer` reuses the same window checks).
- C5 — `Claude.usageEndpoint` field (claudeengine.go) → test seam forced by C1's tests.
- C6 — doc.go:157-166, doc comments on `ReserveAccount`, `ReserveLaunchRoom`, `judgeAccounts`, `usageWindow` doc → forced by C1–C3 (made stale).
- C7 — tests and recordings: `selfreading_test.go`, `selfreading_contract_test.go`, `testdata/usageendpoint/*.json`, `source.yaml` → forced by C1, C2, C4.

**Findings:** none. Every change traces to a goal point or is forced by one that does; every goal point has a change that builds it.

Tool calls: none. No throwaway repositories created.
