---
round: 1
ledger:
    - key: stopped-mail-reads-as-pending-revive-inject
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: stopped-notice-skips-held-beam-orch
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: wrong-way-out-for-refused-sends
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: operator-waiting-session-handed-to-orch
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: unlanded-notice-carries-pane-text
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: no-test-for-revive-telling-parent
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: docs-omit-unlisted-session-states
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: dobby-first-revive-comments-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised eight findings, all open: one BLOCKING, three MEDIUM and four LOW.
The review says the diff builds what was asked, but the new stopped notice mail blocks the orch's own revive, and some notices name a wrong step or can reach the wrong orch.
The reviewer ran tier 0 on `internal/tenderengine` and `internal/tendercli` and tier 1 on `internal/tendercli` with no failure; the findings come from reading the code and were not reproduced.
