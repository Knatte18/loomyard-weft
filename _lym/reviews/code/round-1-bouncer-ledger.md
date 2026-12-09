---
round: 1
ledger:
  - key: fast-forward-landing-claimed-not-built
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
---

Round 1 raised one finding: the diff's comments, help text and change description claim a beam only behind its parent
is fast-forwarded at landing, while every landing path writes a merge commit.
Fixing it means choosing between correcting the claims and building the fast-forward in Finalize, so it needs a fresh review.
Two other candidate findings were rejected in the review, and the review merged the remaining duplicates into this one.
