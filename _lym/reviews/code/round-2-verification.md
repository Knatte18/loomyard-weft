---
round: 2
entries:
  - key: check-account-number-key-literal
    status: closed
    finding: F2
    reason: "Commit 102d8dc3c changes CheckAccountNumber's way forward to `--set '%s.%d={}'` and passes registeredAccountsKey, number; the verbs and arguments line up and no literal remains in accountverbs.go."
---
