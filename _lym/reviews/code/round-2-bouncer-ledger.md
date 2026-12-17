---
round: 2
ledger:
    - key: approved-git-policy-still-refused-sbone-commit
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: cs-verify-gate-finished-red-not-stalled
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: git-policy-hold-duration-and-timestamps
      rounds:
        - 1
      status: resolved
    - key: lyt-landing-deploy-not-run-key-cleared
      rounds:
        - 1
      status: resolved
    - key: tenting-left-on-despite-red-step-3
      rounds:
        - 1
        - 2
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: setup-table-not-run-list-disagree
      rounds:
        - 1
      status: resolved
    - key: cs-drift-capture-account
      rounds:
        - 1
      status: resolved
    - key: tented-runs-and-gate-tier-on-record
      rounds:
        - 1
      status: resolved
    - key: sbone-writer-waiting-on-unanswered-question
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: findings-without-board-notes
      rounds:
        - 1
      status: resolved
    - key: readme-index-entry-overstates-unfinished
      rounds:
        - 1
      status: resolved
    - key: setup-omits-mid-trial-build-change
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
# Cross-round narrative

Round 1 raised 11 findings on the third tenter trial report (2 BLOCKING, 7 MEDIUM, 2 LOW).
The common thread was that the report's account of the `cs`, `sbone` and `lyt` runs did not match the hubs' own records.

Round 2 raised 5 findings (1 BLOCKING, 3 MEDIUM, 1 LOW). Seven round-1 keys are resolved.

Still open:

- New: the report omits that `sbone`'s commit was refused after the git policy was approved.
- The `cs` run account: the gate part is corrected, but the time blamed on the blocked fixer is wrong and its expired login is missing.
- The tenting ruling: `shuttle.tenting` is to be off in `cs` and `sbone` and on in `lyt`. Neither hub's config nor the report has changed. The choice itself is settled.
- The reason `sbone`'s question went unanswered is missing.
- The builds `lyt` ran under are not named.
