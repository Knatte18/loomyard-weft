---
round: 1
ledger:
  - key: farmdoc-package-doc-stale-keeps
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: listener-join-docs-stale-keeps
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: name-destination-loses-alias-ssh-settings
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings. F1 and F2 are stale doc wording ("keeps" where the name fallback now means "names"), and the review gives the exact replacement text for both. F3 is an author decision: accept that a destination taken from the directory name drops an alias's ssh settings, or document that limit in the `nameDestination` doc comment. None is gating.
