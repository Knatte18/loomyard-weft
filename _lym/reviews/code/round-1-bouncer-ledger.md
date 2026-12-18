---
round: 1
ledger:
    - key: login-installs-unverified-plugin-tar
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: failed-install-strands-farm-and-demotes-peer
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: no-pending-record-covers-install
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: first-release-falls-back-to-link-push
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: gate-farm-forced-command-clause-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: farmserve-doc-names-old-forced-command
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: start-error-counts-as-failed-check
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: interrupted-swap-back-misreported
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: failed-record-write-failure-only-warns
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: payload-write-error-lost
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: early-return-leaves-farm-marked-down
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: lacking-cause-names-wrong-serial
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: deploy-lock-ignores-listener-context
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: test-start-hangs-cleanup
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: login-subtests-not-parallel
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 (first round, no prior ledger) raised 15 findings: F1 BLOCKING design (unverified plugin tar), F2 and F3 MEDIUM design (failed install, no pending record), F4 MEDIUM decision (first-release link fallback), F5 MEDIUM consistency (stale PATTERN-gate-farm clause), and nine LOW/NIT findings F6–F15.
All are open. Verdict CONTINUE.
