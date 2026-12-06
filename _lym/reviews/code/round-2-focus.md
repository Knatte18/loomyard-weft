---
round: 2
focus:
  - "In internal/shuttleengine/claudeengine/accountrow.go, `writeSettledRow` calls `decideRow` inside `updateAccountFile`'s closure, which reaches `pickRow`, `judgeAccounts` and `refreshStaleReadings` in pickorder.go, a request bounded at five seconds. Settle whether any path now holds the hub account file's lock, or the session ledger's lock, across that request."
  - "In internal/shuttleengine/claudeengine/selfreading.go, `parseUsageAnswer` turns the endpoint's fractional `resets_at` into a whole-second reset that `mergeUsage` compares with the stored reset. Settle whether a reset the status line stores rounded can make `mergeUsage` drop a self-taken window it should keep."
  - "Where the diff changes a doc comment on `accountWindows`, `statusLineWindowLengths` or `accountAccessToken`, or a doc in docs/reference/claude-accounts.md, settle whether the text matches what the code now does with the usage endpoint."
---

Focus entries point at where to look; the review stays a full read of the range.
