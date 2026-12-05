---
round: 1
ledger:
  - key: d5-landing-halt-kind-nonexistent
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d5-budget-only-rerun-overrides-rule
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d1-batched-event-can-be-lost
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d1-late-event-window-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d1-flush-scope-drops-triage-outcomes
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d4-granted-round-has-no-actor
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d8-digest-cannot-tell-wake-from-batched
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d9-board-guard-bound-partly-unstated
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d3-closes-segment-on-unchecked-premise
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: open-risks-parent-questions-triage-scope-and-entry-rules
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: d4-harden-bouncer-segment-unstated
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: d9-release-order-table-disagrees
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: acceptance-test-tiers-missing
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened every key above.
The design gaps cluster in the batched-event path (D1, with D8's counting and D9's triage outcomes),
in the halt and cap handling (D3, D4, D5), and in the bound of D9's board guard.
The Open risks questions on D9's triage agent scope and on D5 and D6 departing from entry rules 3 and 4
await the run's parent.
