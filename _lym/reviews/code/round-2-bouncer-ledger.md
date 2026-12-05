---
round: 2
ledger:
  - key: binary-check-cuts-trim-in-flight
    rounds: [1]
    status: resolved
  - key: locate-failure-reported-as-empty-path-trim
    rounds: [1]
    status: resolved
  - key: tick-doc-overstates-trim-every-tick
    rounds: [1]
    status: resolved
  - key: overview-omits-dobby-trim
    rounds: [1]
    status: resolved
  - key: beam-landings-do-not-mark-trim-due
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: blast-radius-names-less-than-change-breaks
    rounds: [1]
    status: resolved
---

Round 1 raised six findings, one gating at MEDIUM.
Round 2 resolved five of them: the binary check now waits for a trim in flight, a locate failure reports its own error, the tick doc and the overview match the code, and the blast radius reads `gate`.
The sixth, `beam-landings-do-not-mark-trim-due`, stays open at LOW: only landings into the prime mark a trim due, and the review asks for a seam that reads landings under any parent.
