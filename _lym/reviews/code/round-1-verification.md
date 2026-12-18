---
round: 1
entries:
  - key: sweep-test-stand-in-remover
    status: closed
    finding: F1
    reason: "f1b40d8fb deletes the stand-in remover rows from TestSweep and adds TestSweepUserTempRemovesATreeTheUserCannot, which drives sweepUserTemp with the real remover; d6487f4c9 keeps that remover wired on Linux"
---
