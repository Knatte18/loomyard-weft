---
round: 1
ledger:
    - key: d9-loop-lock-rules-lose-only-test
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d9-wait-field-zero-value-unstated
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d10-hub-copy-figure-counts-call-sites
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: battencli-tier0-receiver-fake-rules-unplaced
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d9-sleep-seconds-criterion-sampled
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: cap-test-rejection-false-premise
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: d9-injected-clock-and-production-wait-claims
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: d10-after-row-whole-package-unproven
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: d2-criterion-testmain-seam-type
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: d1-row-test-ground-unnamed
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 opened ten findings, all still open.

The two BLOCKING ones sit in D9, the loop lock-wait change: deleting the sleeping subtests drops the only test of three lock rules, and the new fresh-start wait field has no stated zero value while its production builder is out of scope.
The MEDIUM ones concern measurements that do not measure the change (hub copies, sleep seconds), battencli rule tests with no new home, and a cap-test rejection that rests on a false premise about the cost baseline.
The LOW ones are wording and evidence gaps in D1, D2, D9 and D10.
