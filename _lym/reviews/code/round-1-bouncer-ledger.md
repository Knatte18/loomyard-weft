---
round: 1
ledger:
  - key: lacking-packages-test-removed-no-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: policy-written-before-setup-script
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: failed-port-ask-erases-forward-port
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: nil-error-formatted-with-w
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: hubs-lists-ambiguous-shortname
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: loopback-host-connected-before-barred
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
---

Round 1 raised six findings, all open and none gating. F1 (the removed `TestLackingPackages` with no Loosened-Check trailer) is MEDIUM but class consistency. F2 to F6 are design at LOW: the policy-before-script write order, the erased forward port, the nil error formatted with `%w`, the ambiguous short name in `hubs`, and the loopback connect before the bar. F6 changes how the default dial works, so its fix needs a fresh look. No ledger from an earlier round exists.
