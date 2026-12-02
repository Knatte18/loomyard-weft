---
round: 1
ledger:
    - key: migration-warning-literal-key
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: migration-reads-layer-outside-configengine
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: migration-outside-hubreconcile
      rounds:
        - 1
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: pick-ignores-seven-day-cap
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: seed-lost-without-account-dir
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: seed-after-unset
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: account-show-help-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: show-accounts-doc-writes-nothing
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: overview-settings-paragraph-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: migration-info-line-pins-unconditional
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: blocked-account-contradictory-line
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: undecodable-retired-entry-silent
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: mergeusage-readat-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: expiring-quota-text-test-duplicate
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: migration-filters-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 is the first review; every finding is new.
The BLOCKING set is F1 (literal key in the warning), F2 (machine layer read outside `configengine`) and F3 (key migration outside `hubreconcile`, no `Pattern-Departure:` trailer).
The gating MEDIUM design set is F4 (seven-day cap on five-hour headroom), F5 (seed lost with no account directory) and F6 (seed after unset).
F7 (stale `account show` help) is MEDIUM `consistency`; F8 to F15 are LOW.
