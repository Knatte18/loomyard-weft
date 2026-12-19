---
round: 1
ledger:
  - key: tenter-network-doc-no-loopback-claim
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: hub-view-doc-no-loopback-reason
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two LOW consistency findings, both docs still saying a tented program reaches no loopback address although `local_tcp: allow` opens its own namespace `lo`.
Nothing gating.
