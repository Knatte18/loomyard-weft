---
round: 1
ledger:
  - key: area-test-carried-fd-vacuous-pass
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: area-doc-overclaims-descriptors-crossing
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two LOW findings.
F1 maps to `area-test-carried-fd-vacuous-pass`: the `TestArea` check on the carried descriptor has no positive control.
F2 maps to `area-doc-overclaims-descriptors-crossing`: the package doc and overview omit the launcher's supervisor socket.
Neither gates the loop.
