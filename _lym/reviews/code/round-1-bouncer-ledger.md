---
round: 1
ledger:
    - key: forgotten-draft-notice-bypasses-settlement-table
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: action-news-age-drops-failed-report
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: windows-stop-before-job-held
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: unloadable-config-holds-success-past-reexec-bound
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: running-action-refusals-omit-stop-verb
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: operator-release-variant-report-has-no-place
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: action-scripts-index-entry-omits-stop-and-report
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: repeated-stop-prints-wrong-caller
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: start-line-claims-script-started
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised nine findings, all open.

- The blocker is the forgotten-draft notice and its action line, which hand the release to the orch without regard to the `release-draft` row of the settlement table.
- The MEDIUM one is the one-hour news cut-off, which also drops the report of an old failed action.
- The rest are LOW and NIT: two edge cases in stopping and settling, and wording in refusals, a stencil, the PATTERN index, the stop output and the start line.

Each finding states its own local correction, so each is marked `mechanical`.
