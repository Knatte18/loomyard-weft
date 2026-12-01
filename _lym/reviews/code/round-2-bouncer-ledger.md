---
round: 2
ledger:
  - key: farmenv-drops-session-equal-entries
    rounds: [1]
    status: resolved
  - key: core-limit-row-unchecked-under-gate
    rounds: [1]
    status: resolved
  - key: prlimit64-probe-passes-without-filter
    rounds: [1]
    status: resolved
  - key: prebuild-path-untested
    rounds: [1]
    status: resolved
  - key: server-log-destination-untested
    rounds: [1]
    status: resolved
  - key: openlog-before-ramroot-fallible-steps
    rounds: [1]
    status: resolved
  - key: other-linux-arch-no-build
    rounds: [1]
    status: resolved
  - key: probe-rows-missing-filter-branches
    rounds: [1, 2]
    status: open
    class: design
    severity: NIT
    fix: mechanical
  - key: sent-path-unpinned
    rounds: [1]
    status: resolved
  - key: server-core-limit-unpinned
    rounds: [1]
    status: resolved
  - key: core-limit-fallback-keeps-zero
    rounds: [1, 2]
    status: open
    class: scope
    severity: LOW
    fix: design-wrong
  - key: no-disk-log-claim-too-wide
    rounds: [1]
    status: resolved
  - key: pattern-gate-farm-clauses-unmapped
    rounds: [1]
    status: resolved
  - key: summary-hub-env-path-claim
    rounds: [1]
    status: resolved
  - key: setrlimit-eperm-swallowed
    rounds: [1]
    status: resolved
  - key: runner-removes-session-bus-vars
    rounds: [1]
    status: resolved
---

Round 1 raised sixteen findings, one BLOCKING and five MEDIUM among them.
Round 2 resolved fourteen of them.
Two stay open.
`core-limit-fallback-keeps-zero` is a scope LOW: `LimitCoreDumps` still reports success at a core limit of 0, and the fix awaits a parent ruling.
`probe-rows-missing-filter-branches` is a design NIT: the probe rows now exist, but the doc misnames the untested foreign-architecture gap.
Neither blocks convergence.
