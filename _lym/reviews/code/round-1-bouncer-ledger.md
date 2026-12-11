---
round: 1
ledger:
  - key: prebuilt-lost-line-reads-call-unjudged
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: prune-unlinks-hold-file-under-lock
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: farm-cache-trim-ignores-holds
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: fixer-head-missed-on-unchecked-turn
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: no-test-pins-hold-or-lost-line-emission
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: fresh-build-prune-race-refuses-tier
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: copies-run-omits-lost-line
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: verify-site-docs-list-three-unjudged-kinds
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: cold-fixer-skip-docs-omit-lost-line
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened nine findings.
They cluster on two parts of the change.

- The prebuilt binary hold: the unlink race in the prune, the farm trim that ignores holds, the fresh-build race and the missing tests of the hold.
- The prebuilt-lost line: its call-level reading, its absence from `--copies` runs, its missing emission tests and the docs that do not name it.

The fixer-head finding on the landing's spent halt stands apart from both.

The review left one point unverified for later rounds: whether a farm run's lost line reaches the local run's log.
