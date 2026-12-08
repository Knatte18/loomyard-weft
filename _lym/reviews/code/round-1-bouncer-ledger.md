---
round: 1
ledger:
  - key: first-line-heading-splits-record
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: open-fence-refusal-way-forward
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: trim-drops-first-line-indent
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: one-line-fence-run-refused
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 is the first round.
Its one gating finding is a multi-line decision or rationale opening with an ATX heading, which `labeledParagraph` now writes as a real heading;
the fix adds a new refusal to `insertDecision`, a contract change that needs a fresh review.
The three LOW findings are local corrections:
a way-forward clause for the fence refusal in `lym loom decision add`, keeping a multi-line text's first-line indent, and not refusing a one-line text that starts with a fence run.
