---
round: 3
ledger:
  - key: triage-batch-min-meaning-change-no-reinterpretation
    rounds: [1, 2]
    status: resolved
  - key: halted-run-holds-notes-until-cap
    rounds: [1]
    status: resolved
  - key: sweep-takes-note-waiting-for-its-run
    rounds: [1]
    status: resolved
  - key: filed-by-stamps-slug-of-another-board
    rounds: [1]
    status: resolved
  - key: rename-leaves-filed-by-stale
    rounds: [1]
    status: resolved
  - key: beamcli-package-doc-setting-count
    rounds: [1]
    status: resolved
  - key: filing-run-state-read-from-board-display
    rounds: [2]
    status: resolved
---
Round 1 raised six findings.
Round 2 found four of them fixed, accepted the rename one as withdrawn (a rename refuses an entry holding a run status), kept the reinterpretation one open and raised one about reading the filer's run state from the board status.

Round 3 found both of those fixed and raised nothing new.
No key is open.

Two observations the round 3 review rejected as findings, so they hold no key: driver-filed notes carry no `filed_by`, and a board entry's value of a million or more would be flagged wrongly.
