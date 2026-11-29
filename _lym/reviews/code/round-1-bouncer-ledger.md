---
round: 1
ledger:
    - key: finalize-reuses-inert-carried-entry
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: finalize-scope-diff-green-ancestor-base
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: hub-doc-inert-carry-omits-finalize
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened every key.
The two design keys are two routes by which a Finalize gate call can still rely on a pass of another tree:
a carried entry another gate key recorded for the same tree, and a computed scope that diffs from a green ancestor.
The consistency key is the hub doc `docs/dotnet-hub.md`, which does not say Finalize's gate takes no inert carry.
