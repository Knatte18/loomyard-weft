---
round: 2
ledger:
    - key: done-write-stand-in-forbidden
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: owed-return-unpinned
      rounds:
        - 1
      status: resolved
    - key: on-origin-landing-skip-untested
      rounds:
        - 1
      status: resolved
    - key: done-write-negative-side-unpinned
      rounds:
        - 1
      status: resolved
    - key: record-landing-origin-check-unpinned
      rounds:
        - 1
      status: resolved
    - key: settle-refused-reports-cleared-refusal
      rounds:
        - 1
      status: resolved
    - key: fail-done-write-hand-edits-board-json
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised six findings; round 2 resolved five of them (F2 to F6).
F1 remains: the `DoneWrite` seam is replaced by a hand-written error, and only the parent's ruling on a recorded exception, or a real-state route, closes it.
Round 2 added F7: the round-1 fixer's `failDoneWriteOf` helper hand-edits `board.json`, which `PATTERN-test-stand-ins` forbids.
The review gives F7 a concrete fix through `permkit.Chmod`, so it is mechanical, with unverified assumptions about the pass reaching `DoneWrite`.
