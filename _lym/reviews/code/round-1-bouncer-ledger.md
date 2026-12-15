---
round: 1
ledger:
  - key: hubview-doc-board-server-history-remark
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised one NIT (F1): the package doc in internal/hubview/doc.go:74 refers to the removed board server. The fix is to drop the clause. No other findings are open.
