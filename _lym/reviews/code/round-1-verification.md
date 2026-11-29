---
round: 1
entries:
  - key: fabric-test-code-grows
    status: closed
    finding: F1
    reason: "7d4e68fee (with ab82a03b1) deletes held tests, shares succeedingRunners in export_test.go and records holders, kept rules and Loosened-Check lines; numstat from 19878881c to HEAD gives fabriccore plus fabricengine tests +2585/-2639, a net of -54, so the code shrinks, by a small margin"
---
