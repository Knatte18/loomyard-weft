---
round: 1
ledger:
    - key: d2-fact-struct-read-order
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d2-row-per-deleted-case
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: godriver-settle-effect-and-nil-group-tests
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: red-first-verdict-two-tiers
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: d7-before-cost-rows-not-kept
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d6-no-tier1-after-figure
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: d2-bound-wake-literal-guard
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: d7-measured-time-unpinned
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1, the first round, raised eight findings and all are open.

- The main fault is in D2: filling every fact before the decision cannot keep the Bouncer's branch-only and post-effect reads.
- Three MEDIUM design faults concern what the cut keeps and measures: a row asked for every deleted case, the `TestGoDriver_Settle` effect and nil-group assertions with no home, and D7's before rows being overwritten.
- One consistency fault asks for red-first verdicts at both tiers.
- Three LOW faults are local additions whose text the review already fixes.
