---
round: 2
ledger:
  - key: concurrent-renewals-unserialized
    rounds: [1]
    status: resolved
  - key: auth-status-early-refresh-unverified
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: dobby-no-renewal-after-failed-login-outside-window
    rounds: [1, 2]
    status: open
    class: scope
    severity: LOW
    fix: design-wrong
  - key: login-keep-blocks-tick-no-backoff
    rounds: [1]
    status: resolved
  - key: overview-doc-misses-relogin-row-and-keep
    rounds: [1]
    status: resolved
  - key: merge-danger-door-and-blast-radius
    rounds: [1, 2]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: hub-settings-comment-contradicts-row
    rounds: [1]
    status: resolved
  - key: claude-accounts-doc-login-line
    rounds: [1]
    status: resolved
  - key: restart-ahead-stale-notice-episode
    rounds: [1]
    status: resolved
  - key: transient-unknown-login-end-reposts-notice
    rounds: [1]
    status: resolved
---

Round 1 raised ten findings. Round 2 resolves seven of them:

- The renewers are serialized under a per-config-directory lock in the machine-wide directory (F1).
- The keep renews one account per call, with a back-off record (F4).
- The docs and comments are fixed (F5, F7, F8).
- The notice-state bugs are fixed (F9, F10).

Three keys stay open, all at LOW:

- `auth-status-early-refresh-unverified` (F11): a decision for the parent. Rulings arbiter-r1-53dc8a and parent-18ad1e accept it, and a follow-up note covers it.
- `dobby-no-renewal-after-failed-login-outside-window` (F12): narrowed to a refused, unexpired file token. Closing it would need a new request path, a design change, or acceptance of the gap.
- `merge-danger-door-and-blast-radius` (F13): the summary's blast radius should read `machine`. This is a mechanical fix.
