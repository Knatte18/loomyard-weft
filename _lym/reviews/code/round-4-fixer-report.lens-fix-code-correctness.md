```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the credentials-shape loop added to `TestUsageEndpoint_Contract`, and of the doc sentence added to `loginWithToken`.

Findings:

- LOW — `selfreading_contract_test.go`, the `expiresAt` check. The check reports a missing `expiresAt` key as a failure, because `json.Unmarshal` of a nil `RawMessage` into an int64 errors. `accountAccessToken` deliberately accepts a login with no expiry ("A login that records no expiry gives its token unchecked", `selfreading.go:131`). The test is therefore stricter than the reader on that one case. This matches the review's `fix` text, which says to error when `expiresAt` does not decode into an int64. A `null` value passes. Real Claude Code logins carry `expiresAt`, so no wrong result follows today.

Traces, each ending in a correct outcome:

- **Renamed or missing `claudeAiOauth`:** `credentials.OAuth` is a nil map, so both lookups yield a nil `RawMessage`. Both `Unmarshal` calls error, giving two `t.Errorf` calls, so the test fails.
- **Renamed `accessToken`, or an empty string:** `Unmarshal(nil)` errors, or the token is `""`, so `t.Errorf` fires.
- **String `expiresAt`:** `Unmarshal` into int64 errors, so `t.Errorf` fires.
- **Non-JSON file, or `claudeAiOauth` not an object:** the decode errors, so `t.Errorf` and `continue` run. The test fails and the remaining files are still checked.
- **Missing credentials file:** the loop continues and `filesRead` stays 0 if none exist, so the test skips with the new message. This covers the darwin case.
- **Unreadable file other than not-exist:** `t.Fatalf` names the account number.
- **No value leaks:** the messages carry the account number and field name only.
- **Compile:** the `err` shadowing inside the loop is harmless, and the `errors` and `io/fs` imports are used.
- **Existing token search and skip:** unchanged and still reachable after the loop.
- **Shape match:** the shape `loginWithToken` writes (string `accessToken`, `%d` integer `expiresAt`) satisfies every check, so the new doc sentence is accurate.

The test takes tier3 and needs a real login, so I could not run it. By trace it fails on each drift case above.

Throwaway repositories created: none.

Further tool calls: none. My context already held the changed file and the reader.
