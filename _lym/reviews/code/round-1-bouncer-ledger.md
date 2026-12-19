---
round: 1
ledger:
  - key: failed-lag-read-withholds-change-line
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: lag-memory-keys-whole-line-not-key-set
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: budget-line-event-time-undocumented
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised three findings, all open.

- The tenter policy watch returns on a failed lag read before it posts the change line.
  The fix reverses behaviour that a doc comment states and a test row pins, so it needs a fresh review.
- The docs and change description promise one post per set of keys, while the code compares the whole rendered lag line.
- The budget alert line's event time is stated in no doc after the `doc.go` trim.
