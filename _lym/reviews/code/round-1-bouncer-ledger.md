---
round: 1
ledger:
    - key: session-resume-without-run-dir-under-auto
      rounds:
        - 1
      status: open
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: pacing-keys-named-short-in-overview
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: dobby-reservation-lacks-kind-and-model
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: stale-new-auto-worktree-wording
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: no-test-interleaved-admissions
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: no-test-taken-reservation-not-retaken
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: merge-danger-understated
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: claudeengine-doc-omits-reserve-pick
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: overview-overstates-usage-limit-switch
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: reservation-removed-at-first-activity
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: switch-account-run-record-before-row-write
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: taken-reservation-leaks-on-failed-launch
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: stale-account-wait-misreports-hold
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: duplicated-view-assertion-in-starts-test
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: empty-forecast-parentheses-in-hold-line
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, and every finding is new and open.

- **Account stability on resume:** two session resume paths name no run directory under `auto`.
- **Admission and reservation lifecycle:** the dobby reservation carries no kind or model,
  a reservation outlives the first status line call until activity,
  a taken reservation is not released on one failed launch path,
  and a usage-limit switch writes the run record before the row.
- **Dobby view and log:** a stale account wait and empty parentheses in the hold line.
- **Tests:** interleaved admissions and single-take of a reservation are unpinned, and one view assertion is duplicated.
- **Prose:** short pacing key names, stale wording about when `auto` picks, two inaccurate statements, and an understated merge danger.
