---
round: 1
ledger:
  - key: triage-batch-min-meaning-change-no-reinterpretation
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: halted-run-holds-notes-until-cap
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: sweep-takes-note-waiting-for-its-run
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: filed-by-stamps-slug-of-another-board
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: rename-leaves-filed-by-stale
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: beamcli-package-doc-setting-count
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised six findings, all open.

- The changed meaning of `beam.triage_batch_min` has no `configreg` reinterpretation; the fix also reverses the change description's decision that none is needed.
- A halted run keeps its run status, so its notes wait for the cap, though the board entry names stopping as a release; the fix adds a halt-state set and changes what the docs promise.
- The full-autonomy sweep does not apply the wait-for-run filter that the triage line applies.
- `filed_by` can carry the slug of a run on another board, and a rename does not rewrite it.
- The `beamcli` package doc still counts four triage settings.
