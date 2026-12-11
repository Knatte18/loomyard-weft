---
round: 2
ledger:
  - key: session-bus-open-unbounded
    rounds: [1]
    status: resolved
  - key: journal-unreadable-path-untested
    rounds: [1]
    status: resolved
  - key: bus-back-channel-unproven-live
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
  - key: timeout-hides-journal-cause
    rounds: [1]
    status: resolved
  - key: bus-standin-reuses-journal-recording
    rounds: [1]
    status: resolved
  - key: unrelated-shedverbs-test-fix
    rounds: [1]
    status: resolved
---

Round 1 raised six findings. Round 2 resolved five of them: the bus open is now bounded, the unreadable-journal path is tested, the timeout names the journal cause, the tier0 stand-in uses the production inbox, and the shedverbs edit was reverted. The live-KWin back-channel gap remains open at LOW, accepted by ruling arbiter-r1-7ae50c.
