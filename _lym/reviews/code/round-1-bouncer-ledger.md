---
round: 1
ledger:
  - key: refused-attempt-unreadable-status-loses-judged-key
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: step-failure-after-handed-attempt-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: both-stores-unreadable-doc-and-coverage
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: settled-stop-record-choice-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: refused-attempt-doc-overclaims-at-moved-status
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: busy-step-closes-stop-comment-wrong
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: deps-stoprecord-doc-omits-fallback
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: loadstops-warn-stale
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so every key is new.
The review found that the diff closes the three gaps the task names.
What remains open is one failure path of the refused-attempt hand-back, untested branches around the stop identity,
and comments or messages that misdescribe the behaviour.
