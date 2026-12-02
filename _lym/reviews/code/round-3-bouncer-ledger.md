---
round: 3
ledger:
  - key: migration-warning-literal-key
    rounds: [1]
    status: resolved
  - key: migration-reads-layer-outside-configengine
    rounds: [1]
    status: resolved
  - key: migration-outside-hubreconcile
    rounds: [1, 2, 3]
    status: resolved
  - key: pick-ignores-seven-day-cap
    rounds: [1]
    status: resolved
  - key: seed-lost-without-account-dir
    rounds: [1]
    status: resolved
  - key: seed-after-unset
    rounds: [1]
    status: resolved
  - key: account-show-help-stale
    rounds: [1]
    status: resolved
  - key: show-accounts-doc-writes-nothing
    rounds: [1]
    status: resolved
  - key: overview-settings-paragraph-stale
    rounds: [1]
    status: resolved
  - key: migration-info-line-pins-unconditional
    rounds: [1]
    status: resolved
  - key: blocked-account-contradictory-line
    rounds: [1]
    status: resolved
  - key: undecodable-retired-entry-silent
    rounds: [1]
    status: resolved
  - key: mergeusage-readat-untested
    rounds: [1]
    status: resolved
  - key: expiring-quota-text-test-duplicate
    rounds: [1]
    status: resolved
  - key: migration-filters-untested
    rounds: [1]
    status: resolved
---
Round 1 raised fifteen findings; round 2 resolved all but `migration-outside-hubreconcile`.
Round 3 resolves that key too: commit `f7c47a891` carries a `Pattern-Departure:` trailer for `PATTERN-config-layers`, and the entry's Machine layer rule forbids the headline way for the machine-layer key.
No key is open.
