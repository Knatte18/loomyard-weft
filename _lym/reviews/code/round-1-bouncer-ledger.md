---
round: 1
ledger:
  - key: offered-record-pruned-remails-unchanged-draft
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: project-offer-verdict-reads-other-level
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: stencil-set-deps-drops-existing-depends-on
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: drafts-offered-together-unordered-on-shared-module
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: merge-danger-door-two-way-despite-setting-meaning-change
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: release-test-lost-cycle-exclusion-assertion
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: role-slack-names-removed-released-line
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round.
The gating findings concern how a draft offer is recorded and re-mailed, which level decides a project offer,
and what the draft-offer stencil tells the orch about `depends_on` and ordering.
The rest concern the change description's door call, a dropped test assertion and a stale example in the Slack role.
