---
round: 1
focus:
  - "cmd/lym/testonlycode_linux_test.go, the new `internal/boardengine.planHoldWrite` allowlist entry: does it satisfy the board entry's remedy of removing the dead code or giving it a first caller, or does it only widen the allowlist; and is its `Why` accurate, given that `planHoldWrite` is also called from `internal/boardengine/ownerplan_test.go` and `WriteHold` is itself allowlisted?"
  - "Other allowlist entries in `testOnlyCodeAllowed`: does the test treat an allowlisted function's unexported helper as needing its own entry, and does any sibling helper of an allowlisted function go without one or carry one, so the new entry follows the file's own pattern?"
  - "Commit message 50659ff3e: does its claim that `planHoldWrite` is reached only through `WriteHold` hold against the callers in `internal/boardengine/holdwrite.go` and the tests?"
---

Single-line diff to the test-only code allowlist, so the focus is whether the allowlist route is within the board entry's scope and whether the entry is consistent with its neighbours.
