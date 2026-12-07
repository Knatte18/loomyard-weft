---
round: 2
ledger:
  - key: spawn-test-lowers-shared-core-limit
    rounds: [1]
    status: resolved
  - key: rerun-records-double-call-counts
    rounds: [1]
    status: resolved
  - key: spawn-test-rows-pass-on-others-limit
    rounds: [1]
    status: resolved
  - key: calls-doc-drops-hub-qualifier
    rounds: [1]
    status: resolved
  - key: package-doc-omits-hard-limit-zero
    rounds: [1]
    status: resolved
---

Round 1 raised findings in `internal/gatecli`, on the core-limit spawn test with its package doc and on the gate report's per-call test counts.
Round 2 reports all of them resolved and raises nothing new.
