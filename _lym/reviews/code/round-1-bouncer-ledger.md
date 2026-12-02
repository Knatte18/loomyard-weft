---
round: 1
ledger:
  - key: dobbyengine-tests-fake-foreign-seams
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: battencli-tests-handwrite-foreign-records
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: kept-stall-chased-with-empty-detail
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: failed-read-drops-stall-double-chase
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: no-test-awake-time-gate-verify-overrun
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: overrun-never-posted-only-under-autonomy-on
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: no-test-row-sight-survives-pause-restart
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: no-test-gate-underworktree-filter
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: no-test-child-recipe-and-medians-conversion
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: timing-medians-seam-no-context
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: no-row-session-zero-and-absent-worktree
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 raised eleven findings, all class `design`.
F1 and F2 are the gating BLOCKING pair: new tests fill other modules' seams and records with hand-written stand-ins.
F3 and F4 are wrong-chase paths after a failed read, and F5 is an untested awake-time behaviour.
F6 through F11 are test-coverage gaps plus one cancellation gap in the timing seam.
F1 and F10 are marked `design-wrong` because their fixes move tests across packages or change a seam's signature.
