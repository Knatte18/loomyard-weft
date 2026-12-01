---
round: 1
ledger:
  - key: self-check-removal-contradicts-write-surface
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: summary-says-rm-rf
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: fork-without-report-leaves-repository
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings, none gating.
F1 (the fixer self-check's leftover removal is not named as an exception to the overlay write surface) and F2 (the change description says `rm -rf` where the stencils say `rm -r`) are MEDIUM consistency findings.
F3 (a fork that returns no report leaves its throwaway repository) is a LOW design finding.
All three carry a fix the finding text already spells out.
