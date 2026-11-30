---
round: 2
ledger:
  - key: tier2-flag-withheld-against-decision
    rounds: [1, 2]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: run7-load-beside-misreported
    rounds: [1]
    status: resolved
  - key: tier1-gain-setup-differences-unnamed
    rounds: [1]
    status: resolved
  - key: run2-overlap-overstated
    rounds: [1]
    status: resolved
  - key: tier2-package-count-misstated
    rounds: [1]
    status: resolved
  - key: no-failure-beside-run-unevidenced
    rounds: [1]
    status: resolved
  - key: research-index-missing-report
    rounds: [1]
    status: resolved
---

Round 1 opened every key.
Its blocking one was the flag withheld from tier2; the others concerned the accuracy of the report and the research index.

Round 2 resolved every key but the tier2 one.
The flag is now set for tier2 and the report says so,
but the change description `_lym/landing/summary.md` still says tier2 is not set and asks for the command to be run.
What remains is a local text correction that the finding spells out.
