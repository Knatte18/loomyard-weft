---
round: 1
ledger:
  - key: arbiter-conclusion-withdraws-fresh-decision
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: strandless-marker-arbiter-runs-on
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: orch-text-says-circling-refuses-under-hold
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: orch-reads-overridden-handon-as-fault
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: no-test-overridden-handon-keeps-decision
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: arbiter-doc-one-settler-rule
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: prose-claims-parent-identity-check
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-omits-batten-arbiter
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so no earlier ledger carries forward.
The review confirmed the core override path: the parent's circling call records over a live hold, marks the attempt overridden and stops the arbiter's strand, and the arbiter call hands an overridden attempt on without withdrawing anything.
Its open gating findings are two ordering windows around that path and a missing test.
The first window lies between the record and the mark, where an unmarked arbiter conclusion can withdraw the parent's decision.
The second is a marker read with no strand yet, and `settleExisting` attaching to a live overridden strand.
The test gap is an overridden hand-on at a budget-closed escalation with a pending decision.
The ordering fixes change the seam's contract and stop logic, so they need fresh review; the test row and the prose fixes are mechanical.
The non-gating rest is orch role text that still tells the parent to wait or reads the overridden hand-on as a fault, stale package doc, prose claiming a parent identity check, and a blast radius that leaves out batten's arbiter.
