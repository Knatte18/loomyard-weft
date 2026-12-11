---
round: 1
ledger:
  - key: stripped-entry-placement-check-skipped-when-untented
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: placement-refusal-covers-all-resolved-verbs-undocumented
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: no-record-way-forward-names-step-that-writes-no-record
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings. F1 is the gating one: the placement check in `resolve` runs only for senders judged tented, so a stripped-entry sender with a program claim may skip it. F2 is a documentation gap, because the refusal covers every resolved verb. F3 is a wrong way-forward message in the no-record refusal. All three are open.
