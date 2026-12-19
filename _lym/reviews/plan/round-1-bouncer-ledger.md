---
round: 1
ledger:
  - key: required-layer-matcher-cuts-list
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: hub-tests-fail-on-missing-layer
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: behaviour-docs-on-no-card
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: redundant-untented-typescript-row
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: false-sessionenv-precedent
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: new-code-near-file-length-cap
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: unreachable-outside-root-refusal
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: inadmissible-parse-rows
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: wrong-reason-policy-readers-valid
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 opened nine findings, and none recurs, since there is no earlier ledger.

The serious ones concern tenter v0.16.0 under the shipped `required: true`:

- The required-layer matcher stops at a `;` that lies inside each layer's reason.
- The tier1 hub tests fail rather than skip on a machine that is missing a layer.

The rest are passages stating the old behaviour that no card edits, a redundant test row on a shared fixture, and small corrections to the cards' claims, tests and file placement.
