---
round: 1
ledger:
  - key: polling-toolchain-read-logs-at-info
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: lease-error-prefix-missing-space
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: fabric-vocabulary-guard-skips-lymnet
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: stale-gateslot-farmwire-allow-reason
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: widened-guard-allowances-without-trailers
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: farmserve-header-old-package-path
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised six LOW findings, all left open for the fixer.
Three are design: the listener's polling toolchain reads log at Info, the lease client's error prefixes lost a space, and the fabric-vocabulary guard no longer scans `lymnet/`.
Three are consistency: a stale allow reason for gateslot, widened guard allowances with no Loosened-Check trailer, and an old package path in the farmserve header.
Each finding's text fixes its own result, so all are mechanical.
