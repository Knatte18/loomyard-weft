---
round: 2
ledger:
    - key: fast-forward-landing-claimed-not-built
      rounds:
        - 1
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised the claim that a beam only behind its parent is fast-forwarded at landing, which no landing path builds.
Round 2 found it still present, since no fixer had run.
The arbiter ruled for correcting the claims, and the review's fix text names each line to drop or reword,
so the fix is a local correction and is carried as mechanical with class consistency.
