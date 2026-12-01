---
round: 2
entries:
  - key: fail-done-write-hand-edits-board-json
    status: closed
    finding: F7
    reason: "ffb117819 deletes failDoneWriteOf and the encoding/json import, and both subtests now provoke the done-write failure through makeBoardOriginRefusePushes, a pre-receive hook on the board's origin, so no board.json byte is edited; the package vets clean."
---
