---
round: 5
focus:
  - "internal/shuttleengine/claudeengine/selfreading_contract_test.go, TestUsageEndpoint_Contract: does the test fail, never skip, when a registered account's credentials file exists but its claudeAiOauth.accessToken or expiresAt no longer parses the way accountAccessToken reads it, and does it skip only when no registered account holds a credentials file?"
  - "internal/shuttleengine/claudeengine/selfreading_test.go, loginWithToken: does its doc comment say the hand-written credentials file takes the shape the contract test checks on real logins, and does the written file match what accountAccessToken parses?"
  - "_lym/landing/summary.md, Design decisions, Recordings bullet: does any claim name a recording or source entry that internal/shuttleengine/claudeengine/testdata/usageendpoint no longer holds, which today is only five-hour-not-started.json and source.yaml?"
---

The round 4 findings were fixed after the review; round 5 checks that the fixes hold and the change description matches the diff.
