---
round: 1
ledger:
  - key: non-farm-integration-tests-not-rewritten
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: design-wrong
  - key: research-study-preamble-and-index-not-updated
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: farmbar-fact-collection-rows-removed
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: listener-drain-cause-test-deleted
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: listen-refusals-and-listener-start-unreached
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: status-flow-rewrites-served-gate-config
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: summary-calls-dotnet-crash-unrelated
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: summary-after-runs-not-comparable
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: maystartlistener-doc-describes-caller
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised nine findings, F1 to F9, in the order of the keys above.
None carried over, since this is the first round.
F1 asks for a larger rewrite of the non-farm tests and may need a decision on how far to go.
F3, F4 and F5 restore coverage the range removed without a `Loosened-Check:` trailer.
F6 moves a hub-config write off the shared live farm.
F2, F7, F8 and F9 correct a study's preamble, the change description and a doc comment.
