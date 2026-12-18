---
round: 2
ledger:
  - key: inprocess-pass-rewrites-process-pause-gate-slug
    rounds: [1, 2]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: cancel-end-misses-inprocess-pass-unregistered-children
    rounds: [1]
    status: resolved
  - key: cancel-ends-step-loop-before-watch-driver-hands-back
    rounds: [1]
    status: resolved
  - key: panic-containment-only-on-pass-goroutine
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: anchor-move-check-blind-to-inprocess-pass-before-lock
    rounds: [1]
    status: resolved
  - key: replaced-binary-hold-stalls-all-runs
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: summary-door-two-way-despite-record-format-change
    rounds: [1]
    status: resolved
  - key: summary-omits-unrun-file-length-test
    rounds: [1]
    status: resolved
  - key: new-guard-behaviours-untested
    rounds: [1, 2]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: held-spawn-loses-exit-trigger
    rounds: [1]
    status: resolved
  - key: pass-error-text-empty-without-envelope
    rounds: [1]
    status: resolved
  - key: summary-figures-disagree
    rounds: [1]
    status: resolved
  - key: daemon-wakeups-bullet-says-spawned-pass
    rounds: [1]
    status: resolved
  - key: bootstrap-child-ended-outside-runproc
    rounds: [2]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
---

Round 1 opened thirteen findings.
Round 2 resolved nine of them and added one.

The theme stays the same: a pass moved into the dobby's process, and things that relied on the process boundary need a replacement.

- **Pause gate:** the passes no longer rewrite a slug, but the dobby has no gate at all, so nothing holds or marks a pass's network calls.
  The key keeps its round-1 name.
- **Bootstrap child:** the fix that let a cancel reach it ends it outside runproc, against PATTERN-child-processes.
- **Parent decisions:** the reach of panic containment and the replaced-binary stall are still open.
  Round 2 added that a recovered panic can leave hub locks held, and that a panicking run is retried.
- **Tests:** the pass's panic path and the binary check's in-flight condition are still untested.
