---
round: 1
ledger:
  - key: known-hub-account-dirs-docs-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised F1: the `knownHubAccountDirs` doc and the file header of `machineusage.go` overstate what an area session reads.
The fix is two comment lines, named exactly in the finding.
