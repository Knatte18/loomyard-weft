---
round: 1
ledger:
  - key: records-branch-named-after-author-branch
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: prreview-tests-hand-write-github
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: branch-exists-refusal-wrong-remedy
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: dobby-orphans-review-pair-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: record-pair-keep-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: pattern-pair-remote-orphan-definition
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: shuttle-open-child-exit-not-logged
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: stale-review-entry-keeps-github-reads
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: sequential-github-reads-stall-probe
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: fabricengine-doc-omits-originbranch
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: dobbyengine-doc-old-orphan-definition
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-names-less-than-diff
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: duplicate-leftover-row
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stat-failure-read-as-standing-pair
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
  - key: orphan-notice-window-before-record
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 is the first review, with no prior ledger.
Keys map to findings in order: F1 to F15.

Two BLOCKING design findings lead.
The first is the review pair's records branch, named `<head>-weft` and pushed to origin on removal, against the Wish's records-stay-local bullet.
The second is the hand-written GitHub answers in prreview's tests, against `PATTERN-test-stand-ins`.
Three MEDIUM design findings follow: the branch-exists remedy, the untested dobby keep, and the untested record prune.
The remaining findings are consistency fixes (docs, `PATTERN-pair-remote`, the child exit log, the blast radius, a duplicate test row) and two small robustness items.
