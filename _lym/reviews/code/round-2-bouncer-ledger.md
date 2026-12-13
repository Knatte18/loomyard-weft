---
round: 2
ledger:
    - key: triage-batch-min-meaning-change-no-reinterpretation
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: halted-run-holds-notes-until-cap
      rounds:
        - 1
      status: resolved
    - key: sweep-takes-note-waiting-for-its-run
      rounds:
        - 1
      status: resolved
    - key: filed-by-stamps-slug-of-another-board
      rounds:
        - 1
      status: resolved
    - key: rename-leaves-filed-by-stale
      rounds:
        - 1
      status: resolved
    - key: beamcli-package-doc-setting-count
      rounds:
        - 1
      status: resolved
    - key: filing-run-state-read-from-board-display
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised six findings.
Round 2 found four of them fixed, accepted the rename one as withdrawn (a rename refuses an entry holding a run status), and kept one open.

Open after round 2:

- The changed meaning of `beam.triage_batch_min` is now flagged in the hub's and worktrees' `beam.yaml` files, but not for a value in a board entry's `run_settings`.
- The fix that releases notes of halted and paused runs reads the state from the board status, not through `runfsm` over `pairteardown.ReadRun`'s inputs.
