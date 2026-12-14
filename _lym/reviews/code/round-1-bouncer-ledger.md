---
round: 1
ledger:
    - key: claude-code-markers-break-plugin-tree-hash
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: signed-commit-not-checked-against-built-stamp
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: probe-start-machine-fault-recorded-as-refusal
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: plugin-extract-takes-header-permission-bits
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: release-spool-unbounded
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: listener-digest-hashed-after-toolchain-probes
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: replace-listener-acts-outside-start-lock
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: machine-probebound-never-read
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: dev-build-cause-written-twice
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: static-link-flags-applied-on-darwin
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: stalled-fetch-test-reads-sibling-spools
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: overview-lymrelease-tree-line-incomplete
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: credentialdir-comment-omits-release-key
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, so no key recurs and nothing is carried forward.

It raised 13 findings: 1 BLOCKING, 1 MEDIUM, 9 LOW and 2 NIT.

The two gating ones are both in the release path on a receiving machine.
One is that Claude Code's own marker files in the plugin cache directory enter the tree hash, so a correct install stops counting as held.
The other is that the deploy signs `HEAD` without checking that the built `lym` carries that revision, so every receiver can refuse the release.

The review leaves some points unverified: that the `ly` cache directory gets `.in_use` markers (inferred from other plugins), the `.orphaned_at` name, the Windows compile of the `syscall` errno constants, the macOS link failure and whether macOS is a deploy host, and that the changed stalled-fetch row would still fail with the fetch bound broken.
