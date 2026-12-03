---
round: 1
ledger:
    - key: config-layers-background-stale-window-placement
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: set-verb-writes-window-placement-in-task-worktree
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: mode-from-attributes-template-value-to-machine
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: refusal-way-forward-misses-local-file
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: entry-place-rows-outside-broad-table
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: kept-row-name-contradicts-entry-head-rule
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: unreachable-template-case-in-mode-from
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 is the first round; there is no earlier ledger.
F1 blocks: the config-layers background must name `beam.window_placement` beside the two account keys.
F2 asks the set verb to refuse a write that would not count in a task worktree; it changes a verb's behavior, so it needs a fresh review.
F3 to F7 are local corrections whose text the findings already fix.
