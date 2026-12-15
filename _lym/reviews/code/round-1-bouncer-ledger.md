---
round: 1
ledger:
  - key: tenter-pin-untagged-pseudo-version
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
---

Round 1 (first round, no prior ledger): one finding, F1, mapped to `tenter-pin-untagged-pseudo-version`. The go.mod pin is an untagged pseudo-version while the record asks for a tagged release. The parent confirms the pin or names the tag. Non-gating (class `decision`).
