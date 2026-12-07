---
round: 1
ledger:
  - key: run-watch-stop-start-moves-on-status-rewrite
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: arbiter-hold-withholds-unsettled-stops
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: arbiter-hold-hub-reader-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
---

Round 1 raised three gating findings on the run watch's hold of a stop line.
The hub reader timed the stop by the status file's modification time, which a same-state rewrite moves.
The engine asked about the hold for stops the arbiter does not settle.
The hub reader had no test.
