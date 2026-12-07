---
round: 1
ledger:
    - key: farmlisten-tests-pin-old-protocol
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: crash-report-test-ignores-report-text
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: crash-report-fifo-hangs-runner
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: crash-report-count-unbounded
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: merge-danger-door-two-way
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: unreadable-report-no-closing-line
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 reviewed the change that copies .NET crash reports out of a farm run and bumps the farm protocol version.
The bump left `farmlisten` tests failing, and the new integration test did not check the report's body.
The remaining findings concern robustness of the copy (non-regular matches, unbounded count, a missing closing line)
and the door called in the change description.
