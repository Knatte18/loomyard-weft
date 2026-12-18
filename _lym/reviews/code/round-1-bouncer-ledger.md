---
round: 1
ledger:
    - key: decided-drop-swallows-handback-notice
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: pairrunstate-wiring-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: decision-read-error-discards-state-reading
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 raised three findings. F1 says the drop of a decided round reaches the hand-back notice after an arbiter hand-on, and the fix narrows the drop to run-watch halt lines. F2 says the `pairRunState` wiring has no test. F3 says a failed decision read discards the whole state reading. Nothing is resolved yet.
