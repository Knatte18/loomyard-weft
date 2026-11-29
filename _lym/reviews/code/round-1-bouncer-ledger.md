---
round: 1
ledger:
    - key: fabric-test-code-grows
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
    - key: origin-read-transport-error-chain-lost
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: removal-reads-records-tip-twice
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: remove-result-mapping-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: prune-pair-slugs-read-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: refused-records-push-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: owner-archive-containment-and-branch-name-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: removed-base-tests-lack-loosened-check
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: gone-pair-settle-rule-left-in-engine
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: merge-probes-precede-not-found-refusal
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: prune-hub-read-failure-skips-regeneration
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: remote-warp-landed-read-unrequested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: discard-own-tip-tag-row-missing
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: tier0-phase-requests-unasserted
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: test-names-of-removed-functions
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: set-aside-tip-dead-parameter
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: stale-prune-line-citation
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, and every finding is open.
The BLOCKING item is that fabric's test code grows where the task requires it to shrink.
The gating design items are a lost error chain, an extra git process on removal, and coverage gaps left by deleted tests.
The test-shrinking fix and the coverage fixes pull against each other, so later rounds need to check both together.
