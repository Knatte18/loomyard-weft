---
round: 1
ledger:
  - key: stencil-tool-skip-no-failure-contradiction
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: toolchain-program-names-declared-twice
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: farm-programs-hub-language-unguarded
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: test-row-name-overclaims
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 found that the diff makes the requested change, with the farm proof run once.
The open items are a board-tidy stencil rule that contradicts the new bullet (F1),
toolchain program names declared in more than one place (F2),
a missing empty-name guard on the hub language's program (F3),
and a test row whose name claims more than it checks (F4).
None is gating, so the loop converged.
