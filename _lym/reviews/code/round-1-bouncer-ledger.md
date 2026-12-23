---
round: 1
ledger:
  - key: cancelled-handover-recorded-as-refused-push
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: release-wait-shorter-than-uncancelled-steps
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: texts-claim-all-unbounded-lock-waits-cancel
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: racing-takeovers-act-on-wrong-holder
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: in-process-batten-remote-kill-undocumented
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: unrun-file-length-test-not-named
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: cancelled-lock-wait-subtest-may-not-exercise-wait
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: context-docs-name-only-pause-gate
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pusherdirname-doc-calls-stacks-a-stderr-copy
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so every key is new and open.

The main thread is whether every blocking step on the pusher's path ends with a cancel, and what happens when one does not:
a cancel during a hand-over leaves a failed-push record, the takeover's release wait is shorter than some steps that run on, and the texts claim more cancellation than the code gives.
The remaining findings are a narrow race between takeovers, a weak lock subtest and documentation gaps.

The review ran `go vet` and tier 0 on part of the changed packages and no integration tier.
It traced the cancellation and race findings in the code and did not reproduce them.
