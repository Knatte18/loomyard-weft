---
round: 2
ledger:
  - key: batten-arbiter-strand-never-live
    rounds: [1]
    status: resolved
  - key: failed-arbiter-read-suppresses-stamped-halt-chase
    rounds: [1]
    status: resolved
  - key: batten-run-readers-untested
    rounds: [1]
    status: resolved
  - key: chases-contract-lists-old-stalls
    rounds: [1]
    status: resolved
  - key: no-root-cause-trailer-or-no-bug-fixed
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: halt-chase-min-comment-misses-new-stalls
    rounds: [1]
    status: resolved
  - key: unsettled-key-ignores-folded-repeats
    rounds: [1]
    status: resolved
  - key: added-dobby-behaviours-lack-failing-rows
    rounds: [1]
    status: resolved
---
Round 1's findings are all resolved except the Root-Cause question, which round 2 re-raised as F1.
It is a parent ruling, not a code change, and its class is `decision`, so it does not gate.
