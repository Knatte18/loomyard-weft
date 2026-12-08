---
round: 1
ledger:
  - key: research-preambles-record-undone-actions
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: hub-refusal-names-refusing-verbs
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: overview-describes-working-host-area-start
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: area-contract-drops-kept-behaviour
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: kept-area-parts-lost-integration-tests
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: stale-area-refusal-wrong-way-forward
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: cost-study-index-names-removed-flag
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-understates-reach
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so no earlier ledger carries forward.
The review raised eight findings.
The gating one is BLOCKING: two research studies' preambles and index entries still describe `lym area session`, the ABI 9 ruleset and the attach client's restriction as their acted-on outcome, though the diff removes them.
Three MEDIUM consistency and scope findings cover stale way-forward text in `HubRefusal`, a stale host-start description in `docs/overview.md`, and kept non-Landlock behaviour the diff dropped from `docs/area-contract.md`.
The MEDIUM decision finding on the integration coverage lost with `TestArea` is deferred to the parent, who decides whether to accept the gap until lym calls tenter.
Three LOW findings cover a stale-area refusal's way forward, a cost study index entry naming a removed flag, and the change description's blast radius.
