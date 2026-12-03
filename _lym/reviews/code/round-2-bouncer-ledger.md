---
round: 2
ledger:
  - key: own-records-delete-failure-skips-own-code-delete
    rounds: [1]
    status: resolved
  - key: remove-envelope-drops-own-branch-fields
    rounds: [1]
    status: resolved
  - key: other-landings-engine-read-untested
    rounds: [1]
    status: resolved
  - key: failed-own-records-tag-untested
    rounds: [1]
    status: resolved
  - key: own-code-branch-unlanded-gate-untested
    rounds: [1]
    status: resolved
  - key: run-pusher-reset-gap-loses-landing
    rounds: [1, 2]
    status: open
    class: scope
    severity: LOW
    fix: design-wrong
  - key: merge-danger-door-and-blast-radius
    rounds: [1]
    status: resolved
  - key: measurement-lacks-git-process-count
    rounds: [1, 2]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: wrong-time-cpu-accounting-claim
    rounds: [1]
    status: resolved
  - key: own-records-tag-after-worktree-removals
    rounds: [1]
    status: resolved
  - key: colleague-branch-ending-in-slug-reads-as-own
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: pending-teardown-record-drops-follow-up-tip
    rounds: [1]
    status: resolved
  - key: remove-docs-omit-own-branch-removal
    rounds: [1]
    status: resolved
---

## Rounds 1 and 2

Round 2 resolved the round 1 findings on failure handling, test coverage, the remove envelope and documentation,
and the change description's merge danger and CPU accounting claims.

Still open after round 2:

- **Parent reset:** a landing can still be lost between the tip read and the reset inside `ResetParentToOrigin`.
  The window is narrower than in round 1, and the severity dropped with it.
- **Change description:** the before-and-after figures give no git process count.
  The parent ruled it in scope.
- **Own-branch recognition:** a colleague branch whose last segment equals the slug still reads as the pair's own.
  The parent ruled it in scope.

The round 2 review also lists rejected observations it did not raise:
own archive tag outcomes missing from the removal result, and a held records commit on the own records branch.
