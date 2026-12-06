---
round: 1
ledger:
  - key: doc-run-again-omits-reboot-and-closed-window
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: unrequested-test-change-missing-from-description
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: farm-setup-title-comment-wording
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised three non-gating findings: the run-again wording in the doc and long help, the undescribed `TestFarmPair` change, and the `farmSetupTitle` comment.
Each fix is a local text correction the finding already spells out.
