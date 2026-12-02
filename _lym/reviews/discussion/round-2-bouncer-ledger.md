---
round: 2
ledger:
    - key: d4-skip-rests-on-verify-not-callers
      rounds:
        - 1
      status: resolved
    - key: mixed-result-rerun-clears-budget-finding
      rounds:
        - 1
      status: resolved
    - key: d5-finalize-call-not-always-whole
      rounds:
        - 1
      status: resolved
    - key: d3-touched-set-equated-with-diff-scope
      rounds:
        - 1
      status: resolved
    - key: budget-rerun-test-failure-verdict-unstated
      rounds:
        - 1
      status: resolved
    - key: rerun-measurements-double-count-in-report
      rounds:
        - 1
      status: resolved
    - key: budget-rerun-meets-existing-reruns
      rounds:
        - 1
      status: resolved
    - key: slot-constraint-vs-rerun-routing
      rounds:
        - 1
      status: resolved
    - key: d2-never-cached-claim-unpinned
      rounds:
        - 1
      status: resolved
    - key: d6-window-assumes-every-machine-rebuilt
      rounds:
        - 1
      status: resolved
    - key: tier1-criterion-exempt-margin-unstated
      rounds:
        - 1
      status: resolved
    - key: older-lym-fact-stated-twice
      rounds:
        - 1
      status: resolved
    - key: budget-carrier-flag-excludes-mixed-result
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1's twelve findings are all resolved by round 2's fixes.
Round 2 raised one new BLOCKING design finding, F13: D4's budget-only flag is unset on a mixed result, so no rerun site
(landing `rerunTestFailure`, Webster's end-gate rerun, Weaver's plan-level verify rerun) can keep the first run's budget findings,
and a whole-rerun pass writes the verified-tree entry that a resume skips on.
Its fix changes D4's carrier, so it needs a fresh review in round 3.
