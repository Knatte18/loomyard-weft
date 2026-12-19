---
round: 2
ledger:
    - key: d2-fact-struct-read-order
      rounds:
        - 1
      status: resolved
    - key: d2-row-per-deleted-case
      rounds:
        - 1
      status: resolved
    - key: godriver-settle-effect-and-nil-group-tests
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: red-first-verdict-two-tiers
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: d7-before-cost-rows-not-kept
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d6-no-tier1-after-figure
      rounds:
        - 1
      status: resolved
    - key: d2-bound-wake-literal-guard
      rounds:
        - 1
      status: resolved
    - key: d7-measured-time-unpinned
      rounds:
        - 1
      status: resolved
    - key: d2-wake-restart-no-pure-function
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d4-nil-wait-row-contradicts-shed-driver
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised eight findings, led by D2's fact struct not keeping the Bouncer's branch-only and post-effect reads.

Round 2 resolved that fault and four others, and carried three MEDIUM ones forward:

- The sheddriver flow still omits seam-call order and the loop's own shapes.
- Two red-first merge-base diff cases sit in neither tier.
- D7 still loses the before rows, and a carried after call records no costs.

Round 2 added two BLOCKING design faults:

- The wake-restart rule has no pure function to become rows of; this arose in text rewritten by a round-1 fix.
- D4 asks for a nil row on `Wait`, which `PATTERN-shed-driver` excepts.
