---
round: 1
ledger:
  - key: refused-fix-sentence-overrides-disposition-order
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
---

Round 1 raised one finding, F1:
the sentence in `contracts/stencils/burler/burler-step-fix.md` about a `fix` key proposing validator-refused text
orders a fix unconditionally, overriding the Dispute disposition and the deferral.
The finding gives the replacement wording for the stencil and the change description, so its fix is mechanical.
