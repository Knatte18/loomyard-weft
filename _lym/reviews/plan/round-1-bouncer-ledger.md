---
round: 1
ledger:
  - key: farm-build-cache-not-shared
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: farm-command-env-contradiction
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: design-wrong
  - key: kill-path-misses-command-process-groups
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: overdue-runner-row-reaches-no-kill
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: runner-tests-bypass-startfarm
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: design-wrong
  - key: tier0-deadline-row-waits-production-grace
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: gatecli-package-doc-stale
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: farm-mux-receiver-blocks-connection
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: tier-memory-cap-not-sent
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: farm-lease-missing-release
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: farm-built-stamp-unreadable-in-parity-test
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: caller-deadline-counts-setup-and-cut-prebuild
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: pair-ends-live-listener-without-drain
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: granted-unstarted-lease-escapes-drain
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: nested-slot-inheritance-unreachable-on-farm
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: tar-unpack-writes-through-symlink
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: dial-loop-spawns-nothing-text-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: runner-test-missing-linux-suffix
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: drain-row-refusal-unreachable-via-gate-call
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: farm-path-drops-env-override-and-trimpath-lines
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: longwait-reads-farm-records-unstated
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so every key is new and open.

The weight sits on the farm-side execution cards: the runner's env, caches and nested slot, the server's kill path and unpack,
and the held connection's data handling.
A second group is on the caller and listener side: the deadline, the drain's coverage of leases and address changes,
and what a local attempt does that the farm path drops.
The rest are tests that cannot reach what they assert or break a testing PATTERN, and text left stale.
