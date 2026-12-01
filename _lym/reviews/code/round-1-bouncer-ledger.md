---
round: 1
ledger:
  - key: farmenv-drops-session-equal-entries
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: core-limit-row-unchecked-under-gate
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: prlimit64-probe-passes-without-filter
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: prebuild-path-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: server-log-destination-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: openlog-before-ramroot-fallible-steps
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: other-linux-arch-no-build
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: probe-rows-missing-filter-branches
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: sent-path-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: server-core-limit-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: core-limit-fallback-keeps-zero
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: design-wrong
  - key: no-disk-log-claim-too-wide
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pattern-gate-farm-clauses-unmapped
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-hub-env-path-claim
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: setrlimit-eperm-swallowed
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
  - key: runner-removes-session-bus-vars
    rounds: [1]
    status: open
    class: scope
    severity: NIT
    fix: mechanical
---

Round 1 is the first round; no earlier ledger exists.
The keys map to F1 through F16 in the review's order.
F1 gates alone at BLOCKING: the caller's per-entry equality drop keeps hub env, build-server and tier entries from the farm when the session already holds them.
F2 to F6 gate at MEDIUM: two tests that pass without the behavior they name, the untested prebuild path and log destination, and the log redirect placed before steps that can abandon the RAM root.
F11 and F15 share the `LimitCoreDumps` fallback: dropping the fallback removes both.
