---
round: 1
ledger:
    - key: capture-queued-wait-no-keepwarm-cap
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: start-window-ignores-queue-left-before-expiry
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: queue-wait-paths-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: status-spec-missing-gate-parent-cause
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: shed-driver-background-gate-parent-handback
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: end-races-child-start-record
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: bad-wait-file-hides-queued-child
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: miss-ends-concurrent-capture-child
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: gate-parent-run-question-class-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: drift-baseline-waitdir-unpinned
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: queued-subtest-real-time-wait
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: failed-fresh-start-after-miss-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 mapping: F1 to `capture-queued-wait-no-keepwarm-cap`, F2 to `start-window-ignores-queue-left-before-expiry`, F3 to `queue-wait-paths-untested`, F4 to `status-spec-missing-gate-parent-cause`, F5 to `shed-driver-background-gate-parent-handback`, F6 to `end-races-child-start-record`, F7 to `bad-wait-file-hides-queued-child`, F8 to `miss-ends-concurrent-capture-child`, F9 to `gate-parent-run-question-class-untested`, F10 to `drift-baseline-waitdir-unpinned`, F11 to `queued-subtest-real-time-wait`, F12 to `failed-fresh-start-after-miss-untested`.
The core problem is the drift capture start wait in `internal/driftengine/spawn.go`: unbounded for an agent, and imprecise about when a queued child counts as queued.
The remainder is test coverage and two doc updates for the new `gate-parent` cause.
