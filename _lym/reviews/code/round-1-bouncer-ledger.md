---
round: 1
ledger:
  - key: inherited-command-scope-config-rewidens-transports
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: inherited-override-clearing-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: pattern-bullet-names-too-few-widening-ways
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: change-description-two-false-claims
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised four findings, none gating.
Two concern `HermeticGitEnv`: inherited command-scope git config outranks the neutral protocol keys, and no test row pins the clearing of an inherited override.
Two concern text: the `PATTERN-test-isolation` background bullet and two claims in the change description.
