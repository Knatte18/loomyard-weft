---
round: 1
ledger:
  - key: build-time-measurement-skips-changed-path
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: test-doc-comment-misstates-c-library
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1: the build-time table in the landing summary lacks the full argv and a cold-cache run (F1). A test doc comment says the opposite of what a static link means (F2). Both are consistency findings with exact fixes in the review text. No gating findings.
