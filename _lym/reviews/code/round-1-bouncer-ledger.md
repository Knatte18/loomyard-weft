---
round: 1
ledger:
    - key: relaunch-under-account-no-caller
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: confinement-startlimit-no-caller
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: board-pull-host-head-comparison-leftover
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: gui-spec-still-offers-shim
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: lym-files-entry-names-removed-exception
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: overview-tree-entries-fused
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: description-session-ending-verbs-in-tent
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: description-running-shim-sessions
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: configentries-comment-names-wrapped-handle
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: description-not-run-tests-missing
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 found ten items, all open. The review says the removal does what the goal asks. What remains is of three kinds: code the cut left without a caller, text that still describes the removed parts, and gaps in the change description. The review was from reading alone, with no build, test or gate run.
