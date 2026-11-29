---
round: 1
ledger:
    - key: stage-reporter-ticker-not-in-unbounded-wait-list
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: stage-reporter-timer-behaviour-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: stage-reporter-production-wiring-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: change-description-blast-radius-too-narrow
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: scan-fallback-stage-unasserted
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: every-slot-acquire-error-reported-as-timeout
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: git-subprocess-stages-not-named-as-such
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: stale-stage-name-after-type-load
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 raised its findings in three areas.

- The stage reporter: its ticker is missing from the declared unbounded waits, and neither its timers nor its production wiring is tested.
- The stage names and slot wait: one stage goes unasserted, non-timeout errors read as timeouts, git stages do not say so, and one name goes stale.
- The change description: its blast radius names less than the diff can break.
