---
round: 2
ledger:
    - key: d9-loop-lock-rules-lose-only-test
      rounds:
        - 1
      status: resolved
    - key: d9-wait-field-zero-value-unstated
      rounds:
        - 1
      status: resolved
    - key: d10-hub-copy-figure-counts-call-sites
      rounds:
        - 1
      status: resolved
    - key: battencli-tier0-receiver-fake-rules-unplaced
      rounds:
        - 1
      status: resolved
    - key: d9-sleep-seconds-criterion-sampled
      rounds:
        - 1
      status: resolved
    - key: cap-test-rejection-false-premise
      rounds:
        - 1
      status: resolved
    - key: d9-injected-clock-and-production-wait-claims
      rounds:
        - 1
      status: resolved
    - key: d10-after-row-whole-package-unproven
      rounds:
        - 1
      status: resolved
    - key: d2-criterion-testmain-seam-type
      rounds:
        - 1
      status: resolved
    - key: d1-row-test-ground-unnamed
      rounds:
        - 1
      status: resolved
    - key: d9-release-step-lock-wait-race
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised ten findings (two BLOCKING, in the D9 lock-wait change). Round 2 reports all ten resolved.

Round 2 raised one new BLOCKING finding in D9. The release steps hold the lock about 100 ms under a 400 ms wait, so a late release fails the step. The acceptance criterion's 500 ms cap on any set lock wait bars the long wait that would remove the race. The same fix covers two smaller points in D9's Rationale: how lock waits count as sleep time, and that two fresh-start subtests, not one, wait the production duration.
