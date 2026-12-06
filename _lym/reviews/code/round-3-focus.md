---
round: 3
focus:
  - "internal/shuttleengine/claudeengine/accountrow.go and pickorder.go: settle whether any usage-endpoint request can still run while the hub account file's lock or the session ledger's lock is held, through `writeSettledRow`, `pickRow`, `judgeAccounts` and `launchConfigDir`, and whether the doc comments and the change description state the lock behaviour exactly."
  - "internal/shuttleengine/claudeengine/selfreading_contract_test.go: settle whether the doc comment of `TestUsageEndpoint_Contract` gives the reason the test takes its tier, given what the tier's definition in `PATTERN-test-speed` names."
  - "internal/shuttleengine/claudeengine/selfreading_test.go and testdata/usageendpoint: settle whether any recording the tests read holds content written by hand, and whether the comments that describe its reset times match the file's values."
  - "internal/shuttleengine/claudeengine/selfreading_test.go `loginWithToken`: settle whether the credentials file it writes is a stand-in of an outside thing's file under `PATTERN-test-stand-ins`, and whether a contract test holds its shape."
---

Each entry names a place and the question to settle; none pre-states a verdict.
