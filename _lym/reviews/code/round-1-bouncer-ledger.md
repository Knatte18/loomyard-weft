---
round: 1
ledger:
  - key: piecer-owed-line-attempts-on-fast-ticks
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: piecer-halt-question-chase-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: chases-paragraph-omits-batten-exclusion
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: unnamed-beam-keys-omit-piecer-keys
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: piecer-settle-recorded-as-wake-on-failed-send
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: piecer-settle-recorded-before-failed-drop
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: piecer-verdict-caught-mid-write
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: piecer-context-bound-not-built
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: piecer-escalation-line-contradiction
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised nine findings, none recurring.
F1 and F2 gate at MEDIUM design.
F8 is a decision for the run's parent about the haiku default's context bound.
The rest are local corrections whose fix text fixes the result.
