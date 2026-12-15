---
round: 1
ledger:
    - key: replaced-line-program-literal
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: cause-only-on-seat-table-producer
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: stale-end-line-misattributes-death
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: pane-line-vs-halt-reason
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: test-capture-lacks-lym-prefix
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: capture-failure-logged-debug
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 raised six findings. F1 is a literal `tenter:` in place of the `Program` constant (BLOCKING). F2 says only the seat-table producer names the cause. F3 says a stale end line can misattribute a later death. F4 asks whether tenter's own pane line satisfies the decision, and the parent rules on it. F5 says the test fixtures lack the `lym ` prefix. F6 says a capture failure is logged at Debug. There is no earlier ledger.
