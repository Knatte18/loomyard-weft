---
round: 2
ledger:
  - key: build-stamp-hand-written-stand-in
    rounds: [1]
    status: resolved
  - key: dobbyruns-pause-record-read-unpinned
    rounds: [1]
    status: resolved
  - key: hubslots-tier0-no-counting-row
    rounds: [1]
    status: resolved
  - key: speed-goal-not-met
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: single-serial-template-claim-false
    rounds: [1, 2]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised five findings; round 2 resolved three of them.
The hand-written build stamp, the unpinned pause-record read and the missing tier0 counting row are fixed.

`speed-goal-not-met` stays open as round 2's F1, now labelled `design`.
It asks for `HubSlots`' slot decision as a pure function with a tier0 table, and a two-run measurement of the final tree.

`single-serial-template-claim-false` stays open as round 2's F2.
The comments and summary omit `beamTemplate` from the serial phase's templates.
