---
round: 1
ledger:
  - key: loomcli-quickest-tier1-run-misstated
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: report-not-ending-with-rewrite-and-cut-lists
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: packages-tsv-count-245-not-246
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: earlier-study-median-11-8-not-12-0
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: tier2-median-lower-middle-value
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: rig-time-gap-mixes-tier1-and-tier2
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised six findings, none gating: two MEDIUM (F1 consistency, F2 scope), three LOW and one NIT.
Each fix is a local correction whose text the review already fixes, so all six are mechanical.
