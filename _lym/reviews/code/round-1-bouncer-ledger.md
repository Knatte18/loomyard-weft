---
round: 1
ledger:
    - key: empty-prefix-hides-foreign-run
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: missing-origin-ledger-reads-as-empty
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: run-here-branch-silently-omitted
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: review-author-branch-swept-on-origin
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: archive-tag-reported-before-made
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: summary-promises-moved-branch-reason
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: fail-closed-board-read-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: claim-after-listing-not-seen
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: parent-chain-from-local-board
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: remote-flag-help-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: kept-reason-comment-misses-origin-only
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 found the merged-pull-request half of the change sound and the faults in the origin-only branch sweep and its reporting.
The most serious is that the run-needs-this-branch check can miss another machine's run under an empty branch prefix, so `--apply` deletes its branch.
Related gaps: an origin board tip without the ledger file does not keep the branches, no test drives that fail-closed read, a claim made after the listing is not re-read, and the parent chain comes from the local board.
One choice is open for the run's parent: whether an origin-only sweep may take a reviewed author's branch, which `PATTERN-pair-remote` speaks against.
The rest concerns what the envelope, the help text, a comment and the landing summary say.
