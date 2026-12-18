---
round: 1
ledger:
  - key: finalize-package-over-time-budget
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: finalize-echo-bound-real-time
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: childstarts-comment-names-status-jobs
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings. F1 (BLOCKING): the finalize marker puts `TestTypingLag` at about 100 s into tier 2, past the 60 s package budget, with no exempt entry. F2 (MEDIUM): the test's 2 s echo bound now gates landings. F3 (LOW): the `childStarts` comment still names status jobs. F4 (LOW): the change description's blast radius says `tests`. All are open. There is no earlier ledger.
