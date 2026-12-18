---
round: 1
ledger:
  - key: resumed-member-subtest-depends-on-previous-subtest
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: grouping-project-comment-false-premise
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: fourrowrun-doc-comment-leans-on-another-step
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 was the first round and had no prior ledger. It raised three low-weight findings. F1 is a LOW test-ordering dependence in beamfork_integration_test.go. F2 is a LOW comment whose premise is false for that test. F3 is a NIT about a doc comment that is not self-contained. None is gating.
