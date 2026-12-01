---
round: 1
ledger:
  - key: duplicated-proc-scan-farmkit-farmserve
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: init-wait4-reap-no-pattern-departure
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: process-end-checks-match-only-wrapping-shell
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: test-shared-userns-flag-forces-fallback
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: server-binary-execute-bit-for-run-user
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: shared-cache-contents-stay-root-owned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: mount-walk-skip-rules-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: fallback-retries-on-any-start-error
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: refuse-then-retry-branch-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: run-user-failure-misnames-way-forward
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: bind-remount-clears-nosymfollow
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: orphan-reaping-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: read-only-root-pinned-only-indirectly
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: root-mode-preparation-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: two-lymdirs-constants-claim-farm-go-dir
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so there is no earlier ledger to carry forward.
All fifteen findings of the review are open.
The two BLOCKING findings are repository-rule breaches: a duplicated `/proc` scan in test support, and a `wait4(-1)` reap with no `Pattern-Departure:` trailer.
Four design findings at MEDIUM are gating: a loosened process-end check, a missing execute bit for the run user, root-owned shared cache contents, and an untested mount walk.
The `-test-shared-userns` finding is a `decision` finding that needs the parent's ruling or a redesign, so its fix is `design-wrong`.
The rest are LOW local corrections.
