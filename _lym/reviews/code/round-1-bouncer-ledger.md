---
round: 1
ledger:
    - key: receive-modules-follows-symlinks-as-root
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: pressure-walk-under-scheduler-lock
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: trim-target-unpinned
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: receive-modules-refusals-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: trim-item-kinds-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: download-v-dirs-trimmed-as-one-item
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: stale-trimmed-mark
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: doc-understates-missing-module
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: in-use-marking-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: weigh-trimming-branch-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: frame-cap-fallback-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: gate-status-hold-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: sequential-subtests-no-reason
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised thirteen findings, none carried from an earlier round.
The root-run module install following run-planted symlinks (F1) is BLOCKING.
The scheduler's lock held across a cache walk (F2) changes the design.
The remaining findings are test gaps and local corrections whose text fixes the result.
The key order follows F1 to F13.
