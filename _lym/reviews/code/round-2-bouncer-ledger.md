---
round: 2
ledger:
  - key: lone-leader-stale-task-head-left-out-of-rebuilt-batch
    rounds: [1]
    status: resolved
  - key: no-test-for-young-chain-gate-stopped-by-joiner
    rounds: [1]
    status: resolved
  - key: missing-root-cause-trailer
    rounds: [1]
    status: resolved
  - key: daemon-wakeups-join-watch-misstated
    rounds: [1]
    status: resolved
  - key: docs-claim-every-batch-gate-marked
    rounds: [1]
    status: resolved
  - key: landing-queue-dir-doc-omits-gate-mark
    rounds: [1]
    status: resolved
  - key: overview-landingqueue-line-omits-gate-mark
    rounds: [1]
    status: resolved
  - key: lym-files-cache-list-omits-gate-mark
    rounds: [1]
    status: resolved
---

Round 1 raised eight findings: F1, a lone leader's stale task head left out of a rebuilt batch (BLOCKING);
F2, no flow test for a young chain gate a joiner stops;
F3, a missing `Root-Cause:` trailer;
and F4 through F8, doc wording about the gate mark and the join watch.
Round 2 found every one resolved and raised nothing new.
F1's fix makes `gateWatched` follow the task head the locked merge-in left, pinned by a tier1 phase.
F2's phase pins the `fz.join.joined` check in `leadBatch`.
The review set aside two items below BLOCKING, unraised: a halting ending `leadQueued` drops after a stopped gate, and summary drift.
