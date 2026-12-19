---
round: 2
ledger:
    - key: planglyph-typed-coverage-slotted-loadenv-dropped
      rounds:
        - 1
      status: resolved
    - key: burlerengine-fixinstructionfiles-unmoved
      rounds:
        - 1
      status: resolved
    - key: planparser-row-rule-drops-negative-cases
      rounds:
        - 1
      status: resolved
    - key: loomcli-card8-unlicensed-loomshed-landingshed-cut
      rounds:
        - 1
      status: resolved
    - key: planglyph-serial-flow-tier1-time
      rounds:
        - 1
      status: resolved
    - key: loomcli-stencil-pin-step-leftover-pins
      rounds:
        - 1
      status: resolved
    - key: planglyph-encloseat-unknown-revision-dropped
      rounds:
        - 1
      status: resolved
    - key: overview-card28-cut-misstated
      rounds:
        - 1
      status: resolved
    - key: loomrecipe-reviewbudget-helpers-unplaced
      rounds:
        - 1
      status: resolved
    - key: loomrecipe-blockrecipes-helpers-unplaced
      rounds:
        - 1
      status: resolved
    - key: burlerengine-parentreview-keep-marker-owner
      rounds:
        - 1
      status: resolved
    - key: burlerengine-concludehalf-file-unnamed
      rounds:
        - 1
      status: resolved
    - key: planparser-table-drops-non-count-assertions
      rounds:
        - 2
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
---
## Round 1

Twelve findings.
The recurring pattern was a test-consolidation card that deletes a file or test without placing everything it holds: subtests, negative cases and helpers.

## Round 2

All twelve are reported resolved.
One new BLOCKING finding in the same pattern: card 15's table rows assert only finding counts and card names, so the reparsed-scope check and the way-forward wording checks of `validate_test.go` have no destination.
