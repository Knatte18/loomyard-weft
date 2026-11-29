---
round: 2
ledger:
    - key: config-key-names-literal-in-beammodes-warnings
      rounds:
        - 1
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: queue-numbering-counts-pruned-dependency-as-unmet
      rounds:
        - 1
      status: resolved
    - key: failed-beam-read-drops-whole-settings-row
      rounds:
        - 1
      status: resolved
    - key: merge-danger-calls-pushing-change-two-way
      rounds:
        - 1
      status: resolved
    - key: per-cell-read-failure-isolation-untested
      rounds:
        - 1
      status: resolved
    - key: open-front-task-siblings-still-numbered
      rounds:
        - 1
      status: resolved
    - key: non-dependency-hold-keeps-queue-number
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: config-reconcile-skips-board-rerender
      rounds:
        - 1
      status: resolved
    - key: rerender-test-covers-one-module-one-flag
      rounds:
        - 1
      status: resolved
    - key: loosened-check-trailer-lacks-measured-cause
      rounds:
        - 1
      status: resolved
---
Round 2 closed every round-1 key but the non-dependency hold.

Open:

- Config key naming in `internal/hubgeom/beammodes.go`: reopened, because `readBeamSetting`'s warning still logs the per-task key without its module prefix.
- Queue numbering for a task under an adopt hold (`internal/boardengine/render.go#startOrder`):
  waits on the run's parent to accept the narrower reading or extend it.

The round-2 review also noted, without raising them, untested failure paths and re-render entry points,
and a re-render skipped when a hub-wide config write fails to commit or push after writing the file.
