---
round: 1
ledger:
  - key: own-records-delete-failure-skips-own-code-delete
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: remove-envelope-drops-own-branch-fields
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: other-landings-engine-read-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: failed-own-records-tag-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: own-code-branch-unlanded-gate-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: run-pusher-reset-gap-loses-landing
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: merge-danger-door-and-blast-radius
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: measurement-lacks-git-process-count
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: wrong-time-cpu-accounting-claim
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: own-records-tag-after-worktree-removals
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: colleague-branch-ending-in-slug-reads-as-own
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: pending-teardown-record-drops-follow-up-tip
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: design-wrong
  - key: remove-docs-omit-own-branch-removal
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

## Round 1

The open findings fall into these groups:

- **Removal of the slug's own branches:** how a failed delete or a failed tag in the sequence is handled and reported,
  what the remove envelope, documentation and pending-teardown record show, and how a branch is recognised as the pair's own.
- **Untested loss guards:** the engine read of other runs' landings, the failed own records tag,
  and the unlanded-work gate on the own code branch.
- **Parent reset:** the run pusher's check-then-reset path can still lose a landing.
- **Change description:** the merge danger lines, the missing git process count, and the claim about CPU accounting.

The git process count is a `decision` finding that the review leaves to the run's parent.
