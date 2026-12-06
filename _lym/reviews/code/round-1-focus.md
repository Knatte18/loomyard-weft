---
round: 1
focus:
  - "internal/shuttleengine/claudeengine/selfreading.go `refreshStaleReading` and `writeUsage`: does writing the endpoint's reading keep or drop the `SelfReadAt` mark, and can a failed or empty answer leave a window that makes the next judgment re-request within the span?"
  - "selfreading.go `accountAccessToken`: is an `expiresAt` of 0 or a missing field treated as a valid token, and does any error path, log line or the `Authorization` header carry the token or the credentials file's content?"
  - "selfreading.go `requestUsageEndpoint` and `refreshStaleReadings`: does a hung or slow endpoint bound the time `ReserveAccount` and the judgment take before they hold the ledger lock, and is `http.DefaultClient` following redirects with the bearer token to another host?"
  - "accountverbs.go `parseStatusLine` and `readWindow`: does the refactor keep the status line's accepted and refused windows exactly as before, including the bounds on percentage and the reset-ahead check per window length?"
  - "selfreading.go `parseUsageAnswer`: is the endpoint's `utilization` a percentage on the 0 to 100 scale that `usageWindow.UsedPercentage` holds, and does the contract test and its testdata pin that scale and the null-window case from the recorded live answer?"
  - "Call sites of `refreshStaleReadings`: does every judgment of the accounts the commit message names call it, outside the session ledger's lock, and does any judgment path the message names lack it?"
  - "selfreading_test.go and selfreading_contract_test.go: do the tests duplicate each other's coverage or assert a value computed the way the code computes it, and does the contract test reach the network only when it is meant to?"
  - "_lym/landing/summary.md `## Merge danger`: does the door and blast radius cover the new outward request to the endpoint and the new `self_read_at` field in a record other binaries read?"
---

Seed focus for round 1, set from the diff's shape: a new external boundary, a credential read, a shared usage-record field, and a refactor of the status line parser.
