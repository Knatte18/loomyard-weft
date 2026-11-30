---
round: 2
ledger:
    - key: farm-build-cache-not-shared
      rounds:
        - 1
      status: resolved
    - key: farm-command-env-contradiction
      rounds:
        - 1
      status: resolved
    - key: kill-path-misses-command-process-groups
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: overdue-runner-row-reaches-no-kill
      rounds:
        - 1
      status: resolved
    - key: runner-tests-bypass-startfarm
      rounds:
        - 1
      status: resolved
    - key: tier0-deadline-row-waits-production-grace
      rounds:
        - 1
      status: resolved
    - key: gatecli-package-doc-stale
      rounds:
        - 1
      status: resolved
    - key: farm-mux-receiver-blocks-connection
      rounds:
        - 1
      status: resolved
    - key: tier-memory-cap-not-sent
      rounds:
        - 1
      status: resolved
    - key: farm-lease-missing-release
      rounds:
        - 1
      status: resolved
    - key: farm-built-stamp-unreadable-in-parity-test
      rounds:
        - 1
      status: resolved
    - key: caller-deadline-counts-setup-and-cut-prebuild
      rounds:
        - 1
      status: resolved
    - key: pair-ends-live-listener-without-drain
      rounds:
        - 1
      status: resolved
    - key: granted-unstarted-lease-escapes-drain
      rounds:
        - 1
      status: resolved
    - key: nested-slot-inheritance-unreachable-on-farm
      rounds:
        - 1
      status: resolved
    - key: tar-unpack-writes-through-symlink
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: dial-loop-spawns-nothing-text-stale
      rounds:
        - 1
      status: resolved
    - key: runner-test-missing-linux-suffix
      rounds:
        - 1
      status: resolved
    - key: drain-row-refusal-unreachable-via-gate-call
      rounds:
        - 1
      status: resolved
    - key: farm-path-drops-env-override-and-trimpath-lines
      rounds:
        - 1
      status: resolved
    - key: longwait-reads-farm-records-unstated
      rounds:
        - 1
      status: resolved
    - key: run-ending-before-runner-start-unstated
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: farm-without-go-records-red-tier
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: test-farm-server-never-gets-ram-root
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: refused-remount-row-sweeps-own-setup
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: socket-test-timing-closes-farm-connection
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: design-wrong
    - key: runner-grace-rows-assert-real-time-bound
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: memory-capped-tiers-excluded-against-d16
      rounds:
        - 2
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: build-identity-criterion-untested
      rounds:
        - 2
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
---
Round 1's findings are resolved except two:
the kill path, which still misses the runner's own exit and the prebuild's process group,
and the tar unpack, which can still write outside the tree through a `.git` entry that `git init` follows.

Round 2's new keys fall in three groups.
Farm-side lifecycle and environment: a run that ends before its runner starts, and a farm without Go.
Tests that cannot reach or soundly assert their case: the RAM root under a test server, the remount row,
the socket test's timing and the real-time bounds.
Fidelity to the answer key: the memory-capped tier exclusion against D16, which may need a parent decision,
and the D12 build-identity criterion.

The review's `## Rejected` section notes, without raising a finding, that the added entry on nested gate calls
rests on a premise the code does not match: a hub's code worktree holds no gate config.
