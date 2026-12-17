---
round: 1
ledger:
    - key: api-error-end-unrecognized-by-producers
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: revived-session-ended-at-next-api-error
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: undelivered-resend-leaves-stall-unbounded
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: stall-bound-counts-pause-and-sleep
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: usage-limit-read-before-transcript-lands
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: finished-run-resent-at-zero-retries
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: api-error-judge-spends-a-bounce
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: overview-api-error-ends-out-of-date
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: usage-limit-stall-unbounded
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: reattach-restarts-stall-bound
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: stale-api-error-comments
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: change-description-understates-reach
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1, first round, no prior ledger.

The review finds the activity reading sound and the new bound effective against the reported stall.
The main problem is what happens after the new api-error end: outside the weaver, the producers do not treat it as a transient stop.
The other design findings concern the bound itself: when it resets, what time it counts, sends that never deliver, when the usage limit is read, finished runs and stalled judges.
The rest are documentation, comments, the change description and one open choice on usage-limit stalls, which the review defers to the run's parent.
