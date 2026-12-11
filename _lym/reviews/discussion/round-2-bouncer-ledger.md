---
round: 2
ledger:
    - key: non-starter-dobby-cannot-settle-reflection
      rounds:
        - 1
      status: resolved
    - key: land-handoff-second-friction-note-writer
      rounds:
        - 1
      status: resolved
    - key: note-scan-cannot-read-per-run-layout
      rounds:
        - 1
      status: resolved
    - key: reflection-record-and-start-order
      rounds:
        - 1
      status: resolved
    - key: failed-reflection-retries-without-bound
      rounds:
        - 1
      status: resolved
    - key: land-friction-lock-wait-unbounded
      rounds:
        - 1
      status: resolved
    - key: handoff-mark-after-goto-or-partial-copy
      rounds:
        - 1
      status: resolved
    - key: window-closed-predicate-misreads-goto
      rounds:
        - 1
      status: resolved
    - key: attach-exit-status-and-windows-unpinned
      rounds:
        - 1
      status: resolved
    - key: detach-reaches-operator-terminals-unstated
      rounds:
        - 1
      status: resolved
    - key: handoff-placement-skips-runs-without-code
      rounds:
        - 1
      status: resolved
    - key: machine-start-named-as-predicate-reader
      rounds:
        - 1
      status: resolved
    - key: deploy-rationale-ignores-live-processes
      rounds:
        - 1
      status: resolved
    - key: dobby-attempt-copy-second-writer
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised 13 findings across D1, D2, D4, D5 and D6; round 2's review marks all 13 resolved.

Round 2 raised one new BLOCKING design finding.
D4's dobby step copies the hub directory's friction notes into a fresh attempt directory, keeping the `runs/<slug>/` layout, but names no writer for that copy.
The record already treats a copy as a write under `PATTERN-run-records`, with D2's hand-off copy made by an `internal/friction` function.
The fix routes the attempt-directory copy through that same function and widens the Constraints bullet to match.
It also states that the hub friction lock and its polling wait stay in the callers, because `internal/friction` is a leaf with a closed import set.
That changes the contract of who writes the copies, so it needs a fresh review.
