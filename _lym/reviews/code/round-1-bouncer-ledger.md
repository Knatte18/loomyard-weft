---
round: 1
ledger:
  - key: fabric-test-code-grows
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: clone-late-hub-exists-refusal-lost
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: clone-shortname-validation-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: add-rollback-existing-records-branch-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: add-verdict-error-mappings-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: add-rule-action-list-named-plan
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: moved-checkout-assertion-looser
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: hubwork-wayforward-unused-parameter
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: earlier-layout-lock-file-rule-outside-core
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: prerunseams-doc-names-removed-hook
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: required-seams-doc-omits-add
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so every key is new.

The blocking item is the size of the fabric test code.
Its fix names some duplicate tests and leaves the rest of the cuts open, so the finding text does not fix the result;
it is marked `design-wrong` so that the cut tests get a fresh review.

The gating MEDIUM items are one behaviour regression in the clone flow and three gaps in engine-level test coverage.
The coverage fixes add tests while the blocking item asks for a net shrink, so the two pull against each other.
