---
round: 1
ledger:
    - key: status-line-kind-is-role-not-row-name
      rounds:
        - 1
      status: open
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: read-usage-test-only-in-production-file
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: hub-account-dirs-seam-stands-in-for-hubregistry
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: minimum-active-time-constant-missing
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: open-creel-status-line-assertion-loosened
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: migration-no-seed-check-loosened
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: concurrent-samples-append-out-of-order
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: zero-activity-entry-pruned-at-once
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: claude-accounts-dir-doc-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: record-status-line-subtests-repeat-table
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: open-session-without-board-dir-no-status-line
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: design-wrong
    - key: refresh-seconds-is-a-var
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: operator-settings-flag-may-shadow-status-line
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 raised thirteen findings.
The gating ones are the kind taken from the role rather than the row name, the test-only `readUsage`, the hand-written hub list seam, and the loosened status line assertion.
No finding has recurred, since this is the first round.
