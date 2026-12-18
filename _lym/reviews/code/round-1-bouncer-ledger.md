---
round: 1
ledger:
  - key: inprocess-pass-rewrites-process-pause-gate-slug
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: cancel-end-misses-inprocess-pass-unregistered-children
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: cancel-ends-step-loop-before-watch-driver-hands-back
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: panic-containment-only-on-pass-goroutine
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: anchor-move-check-blind-to-inprocess-pass-before-lock
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: replaced-binary-hold-stalls-all-runs
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: summary-door-two-way-despite-record-format-change
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: summary-omits-unrun-file-length-test
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: new-guard-behaviours-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: held-spawn-loses-exit-trigger
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: pass-error-text-empty-without-envelope
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: summary-figures-disagree
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: daemon-wakeups-bullet-says-spawned-pass
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 opened thirteen findings, all still open.

The main theme is that a pass moved from its own process into the dobby's, and several things that relied on the process boundary no longer hold: the process-wide pause gate slug (BLOCKING), a cancel's reach to a pass's children, the anchor-move check's sight of a pass, and containment of a panic.
The driver can also hand back a failure in the middle of a cancel.

Two keys wait on a parent decision: the reach of panic containment, and the stall behind a replaced binary.

The review left unverified how the network clients reach the installed pause gate, and whether the dobby has a gate installed at all.
