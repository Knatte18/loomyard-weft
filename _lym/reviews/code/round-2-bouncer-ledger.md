---
round: 2
ledger:
    - key: tier0-rows-hand-written-tmux-answers
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: loosened-unreadable-state-checks
      rounds:
        - 1
      status: resolved
    - key: autonomy-write-untested
      rounds:
        - 1
      status: resolved
    - key: autonomy-compose-lines-no-literal-rows
      rounds:
        - 1
      status: resolved
    - key: before-side-commit-departs-from-decision
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: measurements-missing-check-run-and-rerun
      rounds:
        - 1
      status: resolved
    - key: failed-cd-still-runs-autonomy-step
      rounds:
        - 1
      status: resolved
    - key: local-override-makes-reported-level-wrong
      rounds:
        - 1
      status: resolved
    - key: quick-clicks-lose-a-step
      rounds:
        - 1
      status: resolved
    - key: bar-job-warns-every-redraw
      rounds:
        - 1
      status: resolved
    - key: overview-misses-autonomy-verbs-and-toggle
      rounds:
        - 1
      status: resolved
    - key: orchdiroption-doc-names-only-slack
      rounds:
        - 1
      status: resolved
    - key: tmuxrec-recordings-predate-autonomy-toggle
      rounds:
        - 1
      status: resolved
    - key: budget-rows-outcome-not-stated
      rounds:
        - 1
      status: resolved
    - key: blast-radius-names-less-than-diff
      rounds:
        - 1
      status: resolved
    - key: slack-wording-in-shared-toggle-code
      rounds:
        - 1
      status: resolved
---
Round 1 raised sixteen findings; round 2 resolved fourteen of those keys.
Two stay open.

The tier-0 hand-written tmux answers key remains BLOCKING.
Most rule families now decide in pure functions over reedengine's own types.
The `FailedFirstListingIsReturned` row in `listreconcile_test.go` still scripts a failed first listing by hand,
a case the review base drove on a real server at tier 2.

The before-side commit key is a MEDIUM `consistency` finding.
The change description names `062712a75` for the before runs without saying why it departs from the decision's `8808bc6de`.
