---
round: 1
ledger:
  - key: batch-key-drops-dependents-other-language-tier0
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: redfirst-skips-tier-own-build
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: every-row-test-skips-scope-derivation
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: builds-agree-check-before-default-dir
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: importers-vet-takes-tier0-settings
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: redfirst-refusal-names-wrong-build-key
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: dotnet-guide-one-build-per-call
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: farm-and-redfirst-docs-one-build
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-no-code-sentence-too-broad
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 found no BLOCKING defect.
The review reports that a tier of another language runs whole on every path it traced.
The open design problems are in hubs of several languages: the hub's own language is tested less than it should be when tier0 is of another language, and the red-first check can skip a build one tier needs.
The test that should cover every language row does not run a row's scope derivation.
The rest are smaller code points and stale guide text.
The reviewer read these from the code and did not reproduce them in a hub of several languages.
