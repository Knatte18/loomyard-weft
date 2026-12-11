---
round: 2
focus:
  - "Check that the adopt gate key \"adopt\" is declared once as a named constant in internal/gateslot/tiers.go and referenced from goReadGates and internal/adoptcli/check.go, with no repeated literal left, against PATTERN-code-conventions."
  - "Check that the wording of the landing summary, pattern/PATTERN-test-speed.md, docs/research/README.md and docs/research/run-time-savings-study.md about which tiers run whole at each landing matches what internal/landingshed/finalize_narrowing.go#narrowedGate does, including a landing whose merge-in brought no parent commits and another verify passed the tree."
---

Focus targets the fixes to the adopt gate key and to the tier-whole wording.
