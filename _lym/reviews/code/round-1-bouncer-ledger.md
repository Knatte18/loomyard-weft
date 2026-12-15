---
round: 1
ledger:
  - key: frozen-reference-rule-false-after-second-renumber
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: prosemention-comment-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 was the first round, so there was no prior ledger. It raised two findings. Both are wording fixes with no code change. The first is about the frozen-reference rule in the spec, the help texts and the doc comments, which is wrong from the second renumber on. The second is about the ProseMention type comment, which is too narrow for its current uses. Neither gates.
