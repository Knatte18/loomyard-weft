---
round: 1
ledger:
  - key: restore-comment-keeps-old-pr-number
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round and has no prior ledger. F1 is the only finding: the fixture restore comment's fallback does not say to replace the literal PR number 6 in the commands above it. The finding text already gives the fix, so it is mechanical.
