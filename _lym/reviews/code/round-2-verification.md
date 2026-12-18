---
round: 2
entries:
  - key: finalize-package-over-time-budget
    status: closed
    finding: F1
    reason: "3c7116dea sets keysPerCase = 60 at typinglag_linux_test.go:35, with sampleKey and the fail bound derived from it; summary.md records the change and a tier 2 run of 38.7 s, and the fixer report states the same run passed (not rerun here)."
---
