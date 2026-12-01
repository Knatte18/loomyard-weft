---
round: 1
entries:
  - key: drops-create-plan-read-refusal-way-forward
    status: closed
    finding: F1
    reason: "Commit 248e280e2: planCreateTargetsReader wraps a parse error in errPlanUnparsed, decisionVerb refuses it with decisionWayDropsCreateUnparsed, and the new TestDecisionVerb_Refusals row and the reader test pass."
  - key: dead-end-recheck-way-forward-untested-overpromise
    status: closed
    finding: F2
    reason: "Commit 74b9cdd60: the recheckable way forward at runlevel.go now promises only what RecheckFailedBatch does, and the new dead-end row built by a real record-batch done-check failure asserts the full text and passes."
---
