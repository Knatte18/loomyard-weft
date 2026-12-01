---
round: 1
entries:
  - key: duplicate-lym-prefix-constant
    status: closed
    finding: F1
    reason: "Commit 6568cb6a1 exports envconfig.ReservedPrefix (config.go:34, used at lines 85-86), deletes lymVariablePrefix, and farmrun_integration_linux_test.go:228 tests strings.HasPrefix(name, envconfig.ReservedPrefix) with the import in place; no reservedPrefix or lymVariablePrefix remains."
---
