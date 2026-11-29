---
round: 1
entries:
  - key: buildcache-bare-scoper-literal
    status: closed
    finding: F1
    reason: "78d541246 declares ScoperGo, ScoperNone and ScoperDotnet in gateslot/config.go and uses them in scoperRedFirstMode, the scoper validation (now a lookup in that table, commented by 89c52be72), the trims go row and gatecli/tiers.go"
---
