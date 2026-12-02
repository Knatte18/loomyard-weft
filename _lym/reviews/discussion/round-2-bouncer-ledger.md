---
round: 2
ledger:
    - key: hand-pin-vs-stored-row
      rounds:
        - 1
      status: resolved
    - key: d7-status-line-activity-unpinned
      rounds:
        - 1
      status: resolved
    - key: d8-admission-unbounded-thin-rate
      rounds:
        - 1
      status: resolved
    - key: d10-reservation-missing-fields
      rounds:
        - 1
      status: resolved
    - key: d10-admission-not-one-lock-hold
      rounds:
        - 1
      status: resolved
    - key: d10-reservation-lapse-gap
      rounds:
        - 1
      status: resolved
    - key: d8-unweighted-rate-mean
      rounds:
        - 1
      status: resolved
    - key: d6-upgrade-starts-unread
      rounds:
        - 1
      status: resolved
    - key: d9-default-run-resume-vs-d1
      rounds:
        - 1
      status: resolved
    - key: d7-pre-change-sessions-uncounted
      rounds:
        - 1
      status: resolved
    - key: d13-bound-misstates-effects
      rounds:
        - 1
      status: resolved
    - key: d13-relaunch-ends-its-caller
      rounds:
        - 1
      status: resolved
    - key: d1-rename-step-misses-entry-account
      rounds:
        - 1
      status: resolved
    - key: d8-seven-day-criterion-pins-nothing
      rounds:
        - 1
      status: resolved
    - key: t7-config-version-skew-parent-call
      rounds:
        - 1
      status: resolved
    - key: d9-moving-resumes-miscounted
      rounds:
        - 1
      status: resolved
    - key: d1-legacy-number-above-26
      rounds:
        - 1
      status: resolved
    - key: d2-seed-skips-register-refusal
      rounds:
        - 1
      status: resolved
    - key: d2-registry-place-in-hubs-dir
      rounds:
        - 1
      status: resolved
    - key: d8-rate-span-no-upper-bound
      rounds:
        - 1
      status: resolved
    - key: seam-constraint-omits-machine-start-beamup
      rounds:
        - 1
      status: resolved
    - key: d7-account-form-and-no-hub-call
      rounds:
        - 1
      status: resolved
    - key: d1-unset-tool-fact-uncited
      rounds:
        - 1
      status: resolved
    - key: question-ledger-drift
      rounds:
        - 1
      status: resolved
    - key: review-criteria-miss-doc-statements
      rounds:
        - 1
      status: resolved
    - key: support-log-note-among-rejected
      rounds:
        - 1
      status: resolved
    - key: d3-letter-list-default-narrows-auto
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: open-risks-skew-bullet-still-present
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised 26 findings; the round-2 review marks every one resolved, F7 by rebuttal and F15 by the parent's added entries.
Round 2 raises two new keys, both BLOCKING.
F27 (`d3-letter-list-default-narrows-auto`) says D3's `[A]` default narrows `auto` to one account after the upgrade, and D1's list update cannot be atomic with a worktree's beam.yaml rename.
It also says an entry holding only an `account` value is never renamed, because the rename step skips entries without `run_settings`.
F28 (`open-risks-skew-bullet-still-present`) says the Open risks bullet that the added entries settle was never deleted.
