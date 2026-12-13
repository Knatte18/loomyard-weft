---
round: 1
ledger:
  - key: beam-stop-all-no-refusal-to-caller
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: tender-hubdeps-swallows-prime-refusal
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: strand-broker-inprocessreed-rule-mismatch
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: pairteardown-refusal-after-side-effects
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: beam-start-reconciles-before-refusal
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: overview-seam-only-reed-access
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: missing-root-cause-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: wirelocation-refusal-names-no-operation
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, with eight findings: four MEDIUM, three LOW and one NIT.

The common thread is where the tent refusal lands. It is lost in a detached child (`lym beam stop --all`), downgraded to a warning (tender's prime wiring), or raised only after side effects (pair teardown, `lym beam start`). The rest concerns text that disagrees with the code: the strand-broker rule, the overview, a refusal message and a missing commit trailer.
