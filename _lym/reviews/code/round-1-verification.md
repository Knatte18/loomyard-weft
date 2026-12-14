---
round: 1
entries:
  - key: verb-refusal-read-before-wait
    status: closed
    finding: F1
    reason: "33db49165: runAction calls cmd.Wait before verbRefusal reads stdout.Bytes, and the decision case of the integration test now fails on 'gave no refusal'"
  - key: unbounded-waits-outside-wakeup-guard
    status: closed
    finding: F2
    reason: "238e3cdef: open.go and anchor.go are in unboundedWaitFiles, and PATTERN-daemon-wakeups lists moveAnchor's merged two-second wait for passes and view actions"
  - key: circling-action-names-repeated-literals
    status: closed
    finding: F3
    reason: "93f14d7f7: ActionCirclingContinue and ActionCirclingAccept are exported, used in actions.go, inbox.go and inbox_test.go, and in both returns of circlingActions in viewcli/runs.go"
---
