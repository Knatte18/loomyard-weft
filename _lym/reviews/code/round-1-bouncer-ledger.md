---
round: 1
ledger:
  - key: moved-parent-failing-fixer-change-leaves-fix-caps
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: fix-review-and-fixer-before-moved-parent-merge
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: pr-landing-without-queue-entry-mutual-wait
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: pause-ends-behind-wait-for-good
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: failed-queue-read-ends-call
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: summary-overstates-halt-after-fixer-turn
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-door-two-way
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-unrun-changed-test-unnamed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: lock-queue-wait-kind-definition-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: failed-outcome-comments-omit-waiting-run
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: docstring-comment-rules-test-and-takes-moved-parent
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised 11 findings: none BLOCKING, 2 MEDIUM, 8 LOW, 1 NIT, all open.

The two gating ones share one path, a fixer turn that leaves the gate failing while the parent has moved.
There the change is judged at once, which drops its lines from the fix caps and can start a fix review and a new fixer before the parent is merged.

The other open items are two edges of the wait behind queued runs (a pull-request landing with no queue entry, and a covering pause), one choice on a failed queue read, three claims in the change description, two stale definitions and one docstring nit.

The reviewer ran tier 0 of `internal/landingshed`, `internal/landingqueue` and `internal/shedrun` with no failure, and reports that no test shows the four `design` findings failing.
