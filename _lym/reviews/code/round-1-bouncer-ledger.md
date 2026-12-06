---
round: 1
ledger:
  - key: reference-doc-states-unconditional-fallback-cap
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: no-five-hour-window-keeps-cap
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
---

Round 1 raised two non-gating findings.
F1: `docs/reference/claude-accounts.md` still states the fallback cap without the reset exception.
F2: an account with a seven-day reading and no five-hour reading keeps the cap, which is the run parent's ruling.
