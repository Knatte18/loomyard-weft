---
round: 1
ledger:
  - key: signkeep-foreign-offer-taken-as-manifest
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: keeprunning-send-failure-sets-fetchfailed
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: keepfetched-busy-lock-refetches-each-hello
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: releasefetch-doc-names-only-offered-release
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: farmlisten-doc-one-waiting-offer-stale
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised five findings, all LOW or NIT: F1 and F2 are narrow-window design gaps in the keep path, F3 is an open decision on a busy deploy lock, and F4 and F5 are stale doc comments.
Nothing is gating, so the loop converges.
