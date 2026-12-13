---
round: 1
ledger:
  - key: merge-danger-door-two-way-despite-forks-record-key
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: record-model-fallback-when-only-forks-carry-usage
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: role-less-session-bare-suffix-fork-roles
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: cost-help-text-uneven-wrap
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised four findings, none gating.

- The change description calls the door two-way although the session usage record gains a `forks` key that other binaries read and rewrite (F1).
- The record model falls back to the spec's model when only forks carry usage, which can count fork cost twice; the review calls the reach narrow (F2).
- A session with no role gives its forks bare-suffix role names (F3).
- One line of the cost help text is wrapped unevenly (F4).

The review rejected two further concerns: rounding residue in the cost subtraction, and an unpriced session model beside priced forks.
