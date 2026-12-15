---
round: 1
ledger:
  - key: withdraw-answer-lost-holds-gate
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: aborted-note-phase-leaves-stale-refusal
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: resume-line-flag-not-saved-or-retried
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: turn-end-comparison-wrong-reason
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: test-asserts-stencil-static-prose
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised five findings. Two are design-class MEDIUM failure paths around the refusal withdraw: a withdraw whose answer was lost keeps the note gate shut until timeout, and an aborted note phase leaves an unread refusal in the orch's mail. Three are LOW: an unsaved or unretried resume-line flag, a wrong stated reason for the turn-end comparison, and a test asserting stencil prose. There is no earlier ledger.
