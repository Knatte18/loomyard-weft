---
round: 1
ledger:
    - key: cs-verify-gate-finished-red-not-stalled
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: git-policy-hold-duration-and-timestamps
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: lyt-landing-deploy-not-run-key-cleared
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: tenting-left-on-despite-red-step-3
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: setup-table-not-run-list-disagree
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: cs-drift-capture-account
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: tented-runs-and-gate-tier-on-record
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: sbone-writer-waiting-on-unanswered-question
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: findings-without-board-notes
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: readme-index-entry-overstates-unfinished
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: setup-omits-mid-trial-build-change
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
# Cross-round narrative

Round 1 raised 11 findings on the third tenter trial report: 2 BLOCKING, 7 MEDIUM, 2 LOW. All are open, and there is no earlier ledger.

The common thread is that the report's account of the `cs` and `sbone` runs, and some `lyt` claims, do not match the hubs' own records. The corrections also reach `_lym/landing/summary.md`, the research index and the board notes.

The one open choice is `tenting-left-on-despite-red-step-3`, which the review sends to the run's parent.
