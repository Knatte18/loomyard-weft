---
round: 1
entries:
  - key: retile-verb-name-repeated-literal
    status: closed
    finding: F1
    reason: "b6f133fe4 declares retileVerbName with a doc comment in internal/reedcli/retile.go, and both retileCmd's Use and the PersistentPreRunE skip check in internal/reedcli/cli.go use it"
---
