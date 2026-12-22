---
round: 1
ledger:
  - key: tracking-ref-move-merge-conflict
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: remover-refused-read-early-return-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: lock-flow-concurrency-counts-lowered
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: pull-comments-cite-deleted-test
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: research-outcome-overstates-removed-standins
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: planned-assertion-removals-without-measured-cause
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: gate-tier-zero-read-as-no-tier
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: spent-on-earlier-failure-decided-twice
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: remove-origin-unreachable-identity-rule
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: path-ownership-facts-zero-comment
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: benchmarks-kept-tests-unlisted
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: gitrepo-doc-rig-overstated
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised twelve findings: none BLOCKING, six MEDIUM, five LOW, one NIT.
The one gating finding is the merge conflict in `moveTrackingRef` against `7fb00112a`.
The reviewer's proposed reshaping is unverified as to whether it merges cleanly.
The finding on removed assertions asks to leave the removals and defer to the run's parent.
