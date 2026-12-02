---
round: 1
ledger:
    - key: reexec-missing-reap-inherited-children
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: provision-refused-during-swap-hold
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: previous-binary-server-deletes-itself
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: start-lifts-refused-update
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: update-integrity-checks-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: pending-update-second-caller-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: swapped-flag-not-pinned
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: provisions-hold-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: close-at-bound-end-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: lease-down-before-protocol-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: probe-refusal-branches-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: smaller-added-branches-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: update-bound-counts-only-successful-swaps
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: overview-misses-self-update
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised fourteen findings, one BLOCKING.
The key map is F1 to `reexec-missing-reap-inherited-children`, F2 to `provision-refused-during-swap-hold`, F3 to `previous-binary-server-deletes-itself`,
F4 to `start-lifts-refused-update`, F5 to `update-integrity-checks-untested`, F6 to `pending-update-second-caller-untested`,
F7 to `swapped-flag-not-pinned`, F8 to `provisions-hold-untested`, F9 to `close-at-bound-end-untested`,
F10 to `lease-down-before-protocol-untested`, F11 to `probe-refusal-branches-untested`, F12 to `smaller-added-branches-untested`,
F13 to `update-bound-counts-only-successful-swaps` and F14 to `overview-misses-self-update`.
F2 and F8 are linked: the test for the provisions hold pins the during-hold behavior F2 settles.
