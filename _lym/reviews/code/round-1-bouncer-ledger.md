---
round: 1
ledger:
  - key: lone-leader-stale-task-head-left-out-of-rebuilt-batch
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: no-test-for-young-chain-gate-stopped-by-joiner
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: missing-root-cause-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: daemon-wakeups-join-watch-misstated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: docs-claim-every-batch-gate-marked
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: landing-queue-dir-doc-omits-gate-mark
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-landingqueue-line-omits-gate-mark
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: lym-files-cache-list-omits-gate-mark
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round.
The main defect is F1: a lone leader whose locked merge-in moved its task head keeps a stale queue entry.
When a joiner then rebuilds the batch, the chain gate lands nothing and the leader gates alone again.
That costs more gates than the behaviour the change set out to fix.
F2 asks for a flow test of a chain gate that a joiner stops while it is young.
F3 asks for a `Root-Cause:` trailer.
F4 through F8 are doc wording: the daemon-wakeups bullet, the claim that every gate of a batch is marked, and three lists that leave out the gate mark.
