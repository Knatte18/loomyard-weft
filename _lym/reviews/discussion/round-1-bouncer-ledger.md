---
round: 1
ledger:
  - key: run-agent-reaches-operator-actions
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: dev-mode-unbounded
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: reexec-idle-exit-vs-child-in-flight
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: auth-cookie-flow-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: farm-switch-not-governing-placement
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: setting-write-paths-disagree
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: local-waiter-has-no-worktree
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: duplicate-hub-shortname
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: htmx-4xx-not-swapped
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: acceptance-tiers-and-pattern-test-unnamed
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: handed-hub-path-check-and-route
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: child-verbs-outside-runproc
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: dev-mode-layout-source-and-reexec
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: design-wrong
  - key: handed-hubs-lost-on-idle-exit
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: github-import-guard-criterion-vacuous
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: local-farm-dedupe-key
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: design-wrong
  - key: throttle-action-names-no-machine
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: a4-a6-links-before-runs-layout
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: open-risks-settled-lines
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

# Cross-round narrative

Round 1 opened 19 keys, all new.

- Access and trust: the view's action table is reachable by untented run agents, and dev mode serves a writable directory on the operator's origin. Both are BLOCKING.
- Server lifecycle: re-exec and idle exit against child verbs, the lock and port across exec, handed hub paths, and runproc registration.
- Unpinned external facts: the browser's SameSite cookie behaviour and htmx 2's handling of 4xx answers.
- Data and write paths: farm placement settings, setting write paths, waiting-run worktree, duplicate shortnames.
- Smaller record corrections: acceptance tiers, links, throttle argument, open risks.

Not yet traced by any reviewer: whether the A4 notices, the A6 sessions asking and the H4 account windows have readers reachable from another hub's geometry.
