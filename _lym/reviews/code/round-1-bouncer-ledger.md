---
round: 1
ledger:
  - key: preset-takes-over-billed-or-manual-tier
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: own-preset-changes-shared-gate-settings
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: gate-key-covering-lowest-tier-skipped
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: testless-files-leave-language-unjudged
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: unjudged-outranks-green-and-no-test
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: preset-lifts-python-guard-unreported
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: counter-only-language-not-seen-beside
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: no-packages-refusal-names-other-build
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: go-module-refusal-names-wrong-tier
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: row-tests-hold-todays-row-facts
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: guide-example-uses-billed-tier-number
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: viewof-docstring-out-of-date
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: redfirst-gate-says-no-test-judged
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: preset-short-texts-omit-adding-language
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so all 14 keys are new and open.

The gating keys fall in two areas:

- Writing a preset into a hub that has tiers or settings already: which tier is reused, which shared settings are written, and which gate keys get the new tier.
- Red-first with several languages: which changed files make a language count.

The verdict precedence between unjudged, green and no-test ends is an open choice for the run's parent.
