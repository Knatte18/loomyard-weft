---
round: 1
ledger:
  - key: load-during-calls-not-given
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: index-calls-cs-failure-refusal
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two non-gating findings. F1 is the missing during-call load figure in the research report (key load-during-calls-not-given). F2 is the "refusal" wording in the index and the table header (key index-calls-cs-failure-refusal). Both fixes are local doc edits.
