---
round: 1
entries:
  - key: adopt-gate-key-repeated-literal
    status: closed
    finding: F2
    reason: "Commit 050323adb declares const AdoptGateKey = \"adopt\" in internal/gateslot/tiers.go:181 with the requested doc comment, uses it in goReadGates (tiers.go:216), and sets checkGateKey = gateslot.AdoptGateKey in internal/adoptcli/check.go:51."
---
