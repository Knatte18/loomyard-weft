---
round: 1
ledger:
  - key: node-dist-fix-missing-root-cause-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: summary-overstates-no-duplicate-path-guarantee
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two consistency findings and no design finding.
The first asks for a `Root-Cause:` trailer on a new commit.
The second asks to narrow a claim in the change description to the kept tree, with the code left as it is.
