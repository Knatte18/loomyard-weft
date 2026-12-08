---
round: 2
ledger:
    - key: research-preambles-record-undone-actions
      rounds:
        - 1
      status: resolved
    - key: hub-refusal-names-refusing-verbs
      rounds:
        - 1
      status: resolved
    - key: overview-describes-working-host-area-start
      rounds:
        - 1
      status: resolved
    - key: area-contract-drops-kept-behaviour
      rounds:
        - 1
      status: resolved
    - key: kept-area-parts-lost-integration-tests
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: stale-area-refusal-wrong-way-forward
      rounds:
        - 1
      status: resolved
    - key: cost-study-index-names-removed-flag
      rounds:
        - 1
      status: resolved
    - key: blast-radius-understates-reach
      rounds:
        - 1
      status: resolved
    - key: landlock-trials-records-removed-descriptor-closing
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised eight findings; round 2 resolves seven of them, each with an answer citing the line that now holds the fix.
The research preambles of area-access-probes and landlock-abi9, `HubRefusal`'s way forward, the overview's host-start text, the area contract's kept rules, the stale-area cause, the cost study's index entry and the blast radius all hold.

The lost integration coverage from deleting `TestArea` stays open at LOW as a parent decision.
The arbiter ruling `arbiter-r1-373cde` accepts the gap with a follow-up board note, and no fixer work is due in this run.

Round 2 adds one BLOCKING finding: a third study, landlock-trials, still records the area's descriptor closing on trial 7 as standing in its index entry and preamble, though the diff removes `Restrict` and `closeInheritedDescriptors`.
`PATTERN-research-preamble` requires the same change to update both.
