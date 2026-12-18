---
round: 1
ledger:
  - key: burler-package-doc-omits-unpadded-card-stem
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised one finding (F1): the package doc in `internal/burlerengine/doc.go` names two spellings of a plan card's stem, while the code also matches the stem with its number's leading zeros dropped.
The finding gives the replacement line, so the fix is mechanical.
Nothing gating was raised.
