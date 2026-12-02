---
round: 2
ledger:
  - key: card3-tier0-test-spawns-process
    rounds: [1]
    status: resolved
  - key: card7-envkit-nillegal-missing
    rounds: [1]
    status: resolved
  - key: card7-squash-halt-order-reversed
    rounds: [1]
    status: resolved
  - key: card7-index-row-before-protected-refusal
    rounds: [1]
    status: resolved
  - key: keepparentasks-fails-on-dropped-report
    rounds: [1]
    status: resolved
  - key: findlanding-unbounded-ancestry-walk
    rounds: [1]
    status: resolved
  - key: reportcli-doc-misses-landed-verb
    rounds: [1]
    status: resolved
  - key: overview-doc-misses-kept-directory
    rounds: [1]
    status: resolved
  - key: shedrun-doc-misses-kept-and-records
    rounds: [1]
    status: resolved
  - key: card5-no-tier0-estimate
    rounds: [1]
    status: resolved
---

Round 1 raised ten findings; round 2 raised none and closed all of them.
The squash-order finding (F3) was withdrawn after the review confirmed a queued landing can only halt, squash and resume.
The protected-branch index row is accepted as a stated gap in card 7.
