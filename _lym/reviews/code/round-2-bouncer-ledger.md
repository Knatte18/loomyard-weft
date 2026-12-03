---
round: 2
ledger:
    - key: session-resume-without-run-dir-under-auto
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: pacing-keys-named-short-in-overview
      rounds:
        - 1
      status: resolved
    - key: dobby-reservation-lacks-kind-and-model
      rounds:
        - 1
        - 2
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: stale-new-auto-worktree-wording
      rounds:
        - 1
      status: resolved
    - key: no-test-interleaved-admissions
      rounds:
        - 1
      status: resolved
    - key: no-test-taken-reservation-not-retaken
      rounds:
        - 1
      status: resolved
    - key: merge-danger-understated
      rounds:
        - 1
      status: resolved
    - key: claudeengine-doc-omits-reserve-pick
      rounds:
        - 1
      status: resolved
    - key: overview-overstates-usage-limit-switch
      rounds:
        - 1
      status: resolved
    - key: reservation-removed-at-first-activity
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: switch-account-run-record-before-row-write
      rounds:
        - 1
      status: resolved
    - key: taken-reservation-leaks-on-failed-launch
      rounds:
        - 1
      status: resolved
    - key: stale-account-wait-misreports-hold
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: duplicated-view-assertion-in-starts-test
      rounds:
        - 1
      status: resolved
    - key: empty-forecast-parentheses-in-hold-line
      rounds:
        - 1
      status: resolved
---
Round 2 resolved most of the round 1 keys and raised no new key.

- **Account stability on resume:** still BLOCKING.
  Sessions whose records now name a run directory are consistent;
  a resume with no usable run directory still picks twice under `auto`, with different session inputs.
- **Departures from D10:** the dobby reservation carries no kind or model,
  and a reservation is removed at the first status line call with activity instead of the first call.
  No added entry settles either one, and the review reports that the parent holds the ruling on the removal timing.
- **Dobby view:** a stale account wait is now cleared on ticks that reach the candidate loop,
  but survives the early returns of `startReady`.
- **Tests and prose:** the round 1 keys on both are resolved.
