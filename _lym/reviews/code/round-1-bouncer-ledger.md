---
round: 1
ledger:
  - key: unprivileged-start-failure-names-user-namespace
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: lymbin-package-doc-narrow-exemption-bound
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round and has no prior ledger.
The review raised two LOW `consistency` findings: F1 maps to `unprivileged-start-failure-names-user-namespace`, F2 to `lymbin-package-doc-narrow-exemption-bound`.
Both fixes are local text corrections the findings spell out.
Neither is gating.
