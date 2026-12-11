---
round: 1
ledger:
  - key: realign-unbounded-ancestry-probes
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: realign-no-engine-flow-test
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: ended-set-candidates-judge-time
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: kept-diverged-rereads-whole-chains
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: redundant-originjudge-test-row
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: action-base-doc-one-use
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-misstates-no-reflog-case
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 (first round, no prior ledger): seven findings, all open.
F1 (`realign-unbounded-ancestry-probes`) and F2 (`realign-no-engine-flow-test`) are the gating MEDIUM design findings.
F1 changes the read interface (a one-shot ancestor set instead of per-value IsAncestor), so it needs a fresh review.
The rest are local corrections the findings spell out.
