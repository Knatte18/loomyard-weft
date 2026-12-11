---
round: 1
ledger:
  - key: concurrent-renewals-unserialized
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: auth-status-early-refresh-unverified
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: dobby-no-renewal-after-failed-login-outside-window
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: login-keep-blocks-tick-no-backoff
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: overview-doc-misses-relogin-row-and-keep
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: merge-danger-door-and-blast-radius
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: hub-settings-comment-contradicts-row
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: claude-accounts-doc-login-line
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: restart-ahead-stale-notice-episode
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: transient-unknown-login-end-reposts-notice
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

This is round 1, the first round, so there is no prior ledger.
The ten keys map to the review's findings F1 to F10, in order.

Four keys change the design and need a fresh review:
- concurrent-renewals-unserialized (F1) adds a per-config-directory lock and a re-read of the credentials under it.
- auth-status-early-refresh-unverified (F2) is open for the parent and the operator to decide.
- dobby-no-renewal-after-failed-login-outside-window (F3) adds a renewal-request path from a tented waiter to the dobby.
- login-keep-blocks-tick-no-backoff (F4) adds a back-off per account and caps the keep at one account per call.

The other keys are fixes to docs, comments and the summary, plus two small local fixes to state handling (F9, F10).
