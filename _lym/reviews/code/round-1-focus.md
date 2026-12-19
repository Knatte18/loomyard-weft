---
round: 1
focus:
  - "internal/gateslot/budgetrecord.go CostFindingLine and internal/gatecli/ratchet.go confirmed: is the line's wording about the samples true on every path that yields a finding (no re-run, void re-run, package unmeasured, failed or uncosted in the re-run, re-run on another host with or without its own baseline, mixed count and CPU rises), and is Repeated right where rerun.host differs from overrun.Host?"
  - "Does a test check the text CostFindingLine renders for both values of Repeated, and Repeated staying false on the early returns of confirmed? Look at budget_test.go and the gateslot tests of the line."
  - "The line now carries words between the host and the colon: does any reader, test fixture or document match the old shape of a cost finding line, and does the halt note the decision record asks for actually carry this line?"
  - "internal/gatecli/budget_test.go: after the changed figures, does each re-run, other-host and busy-host case still exercise what its name says, and is the slack boundary (exactly factor plus one second, and just past it) covered?"
  - "The allowance changed from the larger of factor or baseline plus a second to factor plus a second: is every statement of the rule (budgetdoc.go, ratchet.go, gateslot doc.go, config.go, template.yaml, PATTERN-test-speed.md) consistent with the code, including for zero-factor, small baselines and the notices for untouched packages?"
  - "The commit message's Root-Cause line and body against the old code and the decision record's two proposed remedies: are the claims accurate, and is any part of the record's What to do left unmet?"
---

Seeded from the committed diff and the decision record; no round has been judged.
The change is one commit: a CPU slack term in the cost ratchet and a Repeated mark on cost findings, shown in the finding line.
