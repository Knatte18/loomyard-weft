---
round: 2
ledger:
  - key: record-only-upsert-records-no-event
    rounds: [1]
    status: resolved
  - key: bolt-replay-of-event-record-untested
    rounds: [1]
    status: resolved
  - key: replay-loss-record-untested
    rounds: [1]
    status: resolved
  - key: prerun-guard-test-lacks-event-replayer
    rounds: [1]
    status: resolved
  - key: boardengine-integration-tests-lack-event-replayer
    rounds: [1]
    status: resolved
  - key: replay-loss-filed-under-unrelated-entry
    rounds: [1]
    status: resolved
  - key: one-append-lines-lose-order
    rounds: [1]
    status: resolved
  - key: blast-radius-names-less-than-diff
    rounds: [1]
    status: resolved
---

Round 1 raised eight findings, and the round 2 review marks each resolved.
Round 2 raised none, so the loop converges with no open key.

Outside the ledger: the round 2 review reports the test-only-code guard failing on `internal/hubevents.ReadSpan`.
It raised no finding there and left the choice of remedy to the run's parent.
