---
round: 1
ledger:
  - key: pattern-held-by-names-deleted-test
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: summary-after-figures-not-from-measure-call
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: summary-baseline-skip-claim-host-unproven
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: summary-reports-local-machine-figure
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings, none gating.
One is a stale test name in `pattern/PATTERN-tent-git-writes.md`.
Three are about `_lym/landing/summary.md`: its After figures, its claim that the old tests skipped at the same point, and a figure from a call on the local machine.
The review rejected two focus concerns (state carried between steps, rules kept by the fold) as not defects.
