---
round: 1
ledger:
  - key: codetip-cache-invalidation-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: headcontains-cache-invalidation-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: overview-profile-and-after-figures-missing
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: firstparent-filter-limit-query-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: headcontains-head-moves-and-back-during-walk
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: origincodetip-doc-omits-kept-reading
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: codetip-key-omits-config-anchor
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: empty-origin-tip-branch-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: unreadable-code-ref-new-failure-unnamed
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 reviewed a change that keeps two answers in process-wide maps keyed by commit SHAs and ends the transition lookup at the newest match.
No BLOCKING finding.
The gating items are two missing tests for cache invalidation.
The other open items are the missing profile and after-change figures, three further test or documentation gaps, two limits of the cache keys, and one unnamed new failure path.
