---
round: 1
ledger:
  - key: lym-files-background-omits-statusline-cache
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: summary-improvement-claim-without-after-figure
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: printf-failure-execs-lym-on-drained-payload
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: cache-write-failure-hides-recorded-line
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: statusline-cache-files-outlive-launches
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: account-reference-omits-cached-statusline
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two documentation or description gaps at MEDIUM, three LOW defects around the status line cache
(the shell fallback, a failed cache write, leftover cache files) and a LOW gap in the account reference.
The entries stand as the review reported them; there is no earlier round to compare.
