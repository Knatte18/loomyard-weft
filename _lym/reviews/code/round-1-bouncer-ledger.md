---
round: 1
ledger:
  - key: pacing-weights-meaning-change-unflagged
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: merge-danger-door-misses-weights-meaning
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: unused-window-score-above-one-long-horizon
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: expired-five-hour-window-pick-order-untested
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: overview-even-pace-wording
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised five findings.
The one that holds the loop open is that the rescaled pick factors change what a set `claude.pacing.weights` value does, with no reinterpretation or load warning.
The merge-danger door call turns on the same question.
The rest are local: the score of an unused window under a long pacing horizon, a missing pick-order test row and one sentence in the overview.
