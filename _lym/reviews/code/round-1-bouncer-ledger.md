---
round: 1
ledger:
  - key: archive-tag-deletion-breaks-pair-remote-rule
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: reports-lose-runs-past-tag-retention
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: tag-age-read-from-commit-date
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: summary-missing-after-compaction-figures
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: pruning-gc-starved-by-shared-stamp
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: idle-full-gc-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: remove-doc-comment-stale-gc
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: retention-days-overflow
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: origin-tag-read-no-deadline
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 is the first round.
The main themes are the deletion of local archive tags (its conflict with the pair-remote rule, its effect on run reports
and how a tag's age is read) and the daily compaction (a shared stamp that starves the pruning gc, and no test of the
full gc).
The three `decision` findings are for the run's parent to settle.
