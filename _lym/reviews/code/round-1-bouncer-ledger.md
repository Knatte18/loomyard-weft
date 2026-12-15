---
round: 1
ledger:
    - key: orchcli-test-handwrites-orch-config
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: refused-defer-silent-to-orch
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: summary-omits-overview-change
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised three findings. F1 (the orchcli watch test writes orch.yaml by hand, against PATTERN-test-stand-ins) is gating. F2 (a refused defer stays silent to the orch) is a decision for the parent. F3 (the change description leaves out the overview change) is a small wording fix.
