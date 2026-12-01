---
round: 1
ledger:
    - key: approve-seam-literal-beside-constant
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: front-task-view-misses-plan-ahead-bound
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: ahead-marked-writer-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: plan-ahead-bound-counts-owned-elsewhere
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: unreadable-judgment-hold-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: buildview-ahead-count-and-no-slot-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: unreadable-plan-ahead-episode-never-recovers
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: beam-status-help-omits-plan-ahead
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: view-counts-cap-held-task-toward-bound
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
    - key: writes-discussion-nested-gate-unpinned
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
First round, so every finding is new and open.
The gating ones are the repeated `approve_seam` literal, the front task's view missing the plan-ahead bound,
and the untested writer of `RunView.AheadMarked`.
The rest concern the plan-ahead bound's counting, test coverage, a warning episode's recovery and the status help.
