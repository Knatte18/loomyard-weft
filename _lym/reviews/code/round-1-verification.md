---
round: 1
entries:
  - key: card-fixer-body-restates-commit-rules
    status: closed
    finding: F1
    reason: "d1d4b69e9 moves the subject, _lym and trailer rules into gatefix-fragment-commit-subject, which commit-rules and gatefix-body-card both include; registered in stencils.go and markers_test.go, card keeps its own staging and leave-uncommitted rules"
---
