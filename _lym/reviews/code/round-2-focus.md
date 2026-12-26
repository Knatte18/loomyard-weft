---
round: 2
focus:
  - "In internal/shedadapters/bouncerdecision.go (routeDecisions, settleDecisionAccept, acceptForOperator), for a Bouncer with OperatorSettles set: can the segment end while the round budget is unspent and a BLOCKING entry the fixer could fix is open, or while the ledger has dropped a key? Does a call resumed after a recorded accept settle the round the same way as the first call? Do rows without the setting behave as before?"
  - "In internal/shedadapters/bouncercarryover.go (carriesOver, addDecisionAcceptFindings), for a goal interview: does every open finding the operator needs reach the carry-over, including a finding of any severity that the fixer handed to the parent and one whose ledger entry is closed or absent?"
  - "Do the statements of what operator_settles_setting does agree with the code: the OperatorSettles field comment in internal/shedadapters/bouncer.go, the paragraph in internal/shedadapters/doc.go, the operator_settles_setting paragraph in contracts/specs/shed-recipe-spec.md and the goal interview text in docs/overview.md?"
---

The entries cover the parts of the change where a fix alters how a goal interview's review settles or what it hands to the operator.
