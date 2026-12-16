---
round: 1
ledger:
  - key: creelcli-doc-omits-untented-strand-sender
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1: one LOW consistency finding (F1). The creelcli package doc does not mention that the daemon also places an untented strand sender. The review gives the replacement text, so the fix is mechanical. There was no prior ledger.
