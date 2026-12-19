---
round: 2
entries:
  - key: deploy-way-forward-key-name-not-full
    status: closed
    finding: F9
    reason: "Commit 66392b8e0 adds gateslot.ReleaseGateKeyName(), which returns keyName(GatesKey + \".\" + ReleaseGateKey), and tools/deploy/main.go:127-129 fills the way forward with it, so it names gate.gates.release in full."
---
