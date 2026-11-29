---
round: 1
ledger:
    - key: config-key-names-literal-in-beammodes-warnings
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: queue-numbering-counts-pruned-dependency-as-unmet
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: failed-beam-read-drops-whole-settings-row
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: merge-danger-calls-pushing-change-two-way
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: per-cell-read-failure-isolation-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: open-front-task-siblings-still-numbered
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: non-dependency-hold-keeps-queue-number
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: config-reconcile-skips-board-rerender
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: rerender-test-covers-one-module-one-flag
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: loosened-check-trailer-lacks-measured-cause
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
First round, so every key is new and open.

The findings fall in these groups:

- Queue numbering in `internal/boardengine/render.go#startPlacesOf` differs from what the dobby starts:
  pruned dependencies, an open front task, and holds other than dependencies.
- Settings reads in `internal/hubgeom/beammodes.go`:
  key names written as literals, a beam dropped on one failed read, and no test of a failed read.
- Board re-render after config writes: reconcile paths skip it, and its test is narrow.
- Records of the change: the Merge danger call and a Loosened-Check trailer.

The non-dependency hold finding asks the run's parent to choose between accepting the narrower reading and extending it.
