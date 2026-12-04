---
round: 1
ledger:
  - key: dotnet-rig-nonzero-exit-prints-no-records
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: summary-misstates-rerun-causes-and-routes
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two LOW findings.
F1: the dotnet farm rig's gate closure ends in `Fatalf` without printing run records on a non-zero exit.
F2: the change description misstates the causes and routes of an empty-Host rerun record.
Neither gates.
