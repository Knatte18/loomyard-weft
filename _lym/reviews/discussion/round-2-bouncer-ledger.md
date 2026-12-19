---
round: 2
ledger:
    - key: d2-loomcli-candidate-verdicts-deferred-to-plan
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d2-burler-function-omits-branches-and-order
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d6-cost-call-may-be-carried-unproven
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: d2-d4-rows-asked-per-case
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: d4-stencilpins-flow-has-no-home
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: d4-single-case-flows-have-no-home
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: parent-entry-redundancy-report-tags-proof-and-cards
      rounds:
        - 2
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: d2-encloseat-inline-precedence-copy
      rounds:
        - 1
      status: resolved
    - key: d2-plain-error-loses-matchable-git-failure
      rounds:
        - 1
      status: resolved
    - key: d5-fixture-deletion-ignores-tier0-readers
      rounds:
        - 1
      status: resolved
    - key: constraints-snapshot-zero-vs-no-tier1-test
      rounds:
        - 1
      status: resolved
---
Round 1 had 9 findings. Round 2 had 7: two new BLOCKING ones and five that carry round-1 keys.

- **D4 flow homes (new, BLOCKING).** `resumerefusal`, `brokerrun` and `smoke_prebootstrap` use hubs that no family flow uses, and D2 moves no `loomcli` rule. The origin-record heal case also lacks an entry through an exported surface.
- **Parent's added entry (new, BLOCKING, `decision`).** It covers the redundancy report's tags, its claim to be proof, and which card carries the other work. Only the run's parent can change it.
- **D2 extraction.** The `loomcli` notice-stamp verdict misreads the per-seam wiring; this reopens the candidate-verdict key. The `burlerengine` function still does not keep today's order.
- **D6.** The `--slug` statement is false.
- **Smaller items.** The acceptance criteria still ask for every branch, and the `stencilpins` step's seed and the file to delete are unspecified.
- **Resolved in round 2.** The `encloseat` copy, the plain-error wrapping, the fixture deletion and the Constraints snapshot.
