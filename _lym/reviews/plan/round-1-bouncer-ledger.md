---
round: 1
ledger:
    - key: planglyph-typed-coverage-slotted-loadenv-dropped
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: burlerengine-fixinstructionfiles-unmoved
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: planparser-row-rule-drops-negative-cases
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: loomcli-card8-unlicensed-loomshed-landingshed-cut
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: planglyph-serial-flow-tier1-time
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: loomcli-stencil-pin-step-leftover-pins
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: planglyph-encloseat-unknown-revision-dropped
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: overview-card28-cut-misstated
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: loomrecipe-reviewbudget-helpers-unplaced
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: loomrecipe-blockrecipes-helpers-unplaced
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: burlerengine-parentreview-keep-marker-owner
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: burlerengine-concludehalf-file-unnamed
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
## Round 1

Twelve findings, all first raised here.
The recurring pattern is a test-consolidation card that deletes a file or test without placing everything it holds: subtests (planglyph typed coverage, EncloseAt), negative cases (planparser) and helpers (burlerengine, loomrecipe).
The two design findings concern the planparser table's row rule and the planglyph flow running serially.

The overview finding's own proposed fix notes that it is unverified whether the gate admits an edit to `## Shared Decisions`.
