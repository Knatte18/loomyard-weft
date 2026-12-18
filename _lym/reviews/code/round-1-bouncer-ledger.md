---
round: 1
ledger:
  - key: landing-gate-passes-with-farm-skips-ran-nowhere
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: rerun-after-farm-drops-skip-count-on-early-exits
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: unrun-count-mixes-local-skips-with-farm-skips
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gate-farm-doc-lacks-closing-line
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings and no earlier ledger exists.

- F1 maps to `landing-gate-passes-with-farm-skips-ran-nowhere` (scope, MEDIUM). The landing gate can pass when the farm's skips ran on no machine.
- F2 maps to `rerun-after-farm-drops-skip-count-on-early-exits` (design, MEDIUM). It is the only gating finding.
- F3 maps to `unrun-count-mixes-local-skips-with-farm-skips` (design, LOW). F2's build-failure fix depends on it.
- F4 maps to `gate-farm-doc-lacks-closing-line` (consistency, LOW).
