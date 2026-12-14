---
round: 1
ledger:
  - key: ruling-wins-line-covers-held-not-in-scope
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: review-stencil-in-scope-rule-contradicts-narrowing-mark
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: false-premise-ruling-resolved-unchecked
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: mid-round-ruling-misses-fixer
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: design-wrong
  - key: narrowing-mark-assumes-ruling-after-in-scope-call
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: recorded-ruling-unused-id
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, and all six findings are open.

The main theme is the new text that lets a later ruling narrow a prior finding.
It reaches held findings it should not (`internal/burlerengine/prompt.go`), disagrees with the review step stencil, and lets a ruling be resolved on without its premise being checked.
Two smaller points concern timing: a ruling recorded mid-round does not reach that round's fixer, and the mark does not order a ruling against the parent's in-scope call.
The last is an unused field on `RecordedRuling`.
