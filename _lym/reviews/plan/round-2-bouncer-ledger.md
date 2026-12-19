---
round: 2
ledger:
    - key: decidehalf-forkmismatch-arms
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: redfirst-verify-arrow-and-final-target
      rounds:
        - 1
      status: resolved
    - key: redfirstrun-exit5-row
      rounds:
        - 1
      status: resolved
    - key: settledecisioncontinue-left-inline
      rounds:
        - 1
      status: resolved
    - key: shedverbs-loop-go-line-budget
      rounds:
        - 1
      status: resolved
    - key: ratchet-files-assumed-to-shrink
      rounds:
        - 1
      status: resolved
    - key: waiterflow-backoff-rows-destination
      rounds:
        - 1
      status: resolved
    - key: redfirst-tier0-test-file-unnamed
      rounds:
        - 1
      status: resolved
    - key: leavestodriver-nil-check
      rounds:
        - 1
      status: resolved
    - key: reroute-file-comment-untargeted
      rounds:
        - 1
      status: resolved
    - key: redfirst-terminal-rule-untested
      rounds:
        - 2
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
---
Round 1 opened ten keys: missing arms, rows or targets in staged functions, one rule left inline, and files near the length cap with no line budget.
Round 2 reports nine of them resolved.

Two keys are open.

- The red-first terminal rule: the planned verdict has a single `failed` value, so no row covers which failed run stops the run or which way forward it names, and the one test asserting this is deleted.
  The proposed fix splits the verdict's values, so it needs a fresh review.
- The fork-mismatch arms of `decideHalf`: added since round 1, but listed after `done accepts` with no precedence stated, so they read as unreachable.

The round 2 review also listed observations on unchanged hunks that it did not raise as findings, so they carry no key:
incomplete helper move lists (cards 2, 6, 10, 17, 24, 32), an incomplete construction-test list (card 7), further rules left inline, a few claims the code disproves (cards 18, 23, 24), and card 35's doc-comment line estimate.
