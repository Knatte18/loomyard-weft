---
round: 1
entries:
  - key: package-budget-unreachable
    status: closed
    finding: F2
    reason: "aae0b3107 deletes Config.PackageBudget from internal/gateslot/config.go and its doc line from doc.go; grep finds no remaining reference in code, docs or _lym/landing/summary.md."
---
