---
round: 1
ledger:
    - key: test-hand-writes-board-record
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: startgoal-test-fakes-other-modules
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: session-guard-passes-on-unreadable-level
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: agent-reenables-auto-after-inherit-off
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: beam-up-race-leaves-auto-off
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: auto-not-off-on-goal-reached
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: board-files-show-wrong-pull-request
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: orch-rules-forbid-start-goal-auto
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: overview-states-ended-autonomy-rules
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: goalwork-record-not-reset-when-auto-on
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: halted-run-reported-as-going-on
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: done-project-gets-withdrawn-reason
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: dobby-package-doc-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: guard-returns-bare-mark-read-error
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: rootdriven-field-doc-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 opened all fifteen keys; none is resolved or recurring.

Two tests break the stand-in rule: one writes the board record by hand, and the start-goal test fakes the modules it depends on, which the review says hid faults in the real guard.

The main code theme is who turns auto on and off under an approved goal: the session guard, a race with Beam-Up, a stale record of the dobby's work, and no auto off for a reached goal.
The last of these is a choice for the run's parent.

The rest is the board's pull request cell, role and doc text that no longer holds, and small messages.
