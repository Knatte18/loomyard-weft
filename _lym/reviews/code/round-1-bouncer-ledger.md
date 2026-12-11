---
round: 1
ledger:
  - key: report-listener-reads-toolchain-once
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: left-behind-drain-line-unsourced-time
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so there was no prior ledger to carry forward.

- `report-listener-reads-toolchain-once` (F1): in docs/research/ts-farm-node-dist-send.md, the section "What the setup depends on" says a listener reads the toolchain once, as it starts. The listener actually rereads the anchor worktree's toolchain at most once a minute and drains when the result differs, which the report's own Left behind line records. The review gives the replacement line word for word.
- `left-behind-drain-line-unsourced-time` (F2): the Left behind drain line cites no source and gives 15:37:39 as the drain time, but that is the `lost.at` time in the sandbox hub's `_bolt/.lym/farm/listener.json`. The review gives the replacement line and names its source.

Neither finding is gating, and the loop converged in round 1.
