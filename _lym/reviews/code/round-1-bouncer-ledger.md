---
round: 1
ledger:
  - key: five-hour-refusal-without-live-reading-reports-fabricated-reset
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: accounts-reference-doc-describes-stored-block
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
---

Round 1 opened both keys.
The first is in `refusalUntil` (`internal/shuttleengine/claudeengine/forecast.go`):
a five-hour window never read, or whose reading's reset passed, can still refuse,
and the reported time is then `now` plus the window's length rather than any window's reset.
The second is `docs/reference/claude-accounts.md`, which still says `lym claude account show` prints the time a usage limit blocks the account until.
