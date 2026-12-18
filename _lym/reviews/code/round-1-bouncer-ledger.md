---
round: 1
ledger:
  - key: pattern-overview-dropped-exceptions
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: dobby-runs-only-dropped
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: tent-exits-untented-mail-ambiguous
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: designer-trigger-misses-overview-above-line
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 found four issues in the PATTERN.md shortening. Two are gating design findings. Shortened entries dropped exceptions for cli-cobra, hub-view and run-relay. dobby-runs lost its `only`. Two LOW consistency findings remain: the ambiguous "untented mail" wording, and a headroom trigger that misses an overview already above the line. Each review fix gives its exact replacement text.
