# Card 5 — drift-capture-compare-flows

**Edit:**
- `internal/driftengine#TestRunCapture`
- `internal/driftengine#TestRunCompare`

**Delete:**
- `internal/driftengine#TestCaptureCurrent`
- `internal/driftengine#TestFailedCaptureError`

**Uses:**
- `internal/driftengine#newCaptureFixture`
- `internal/driftengine#newCompareFixture`
- `internal/driftengine#holdLock`
- `internal/driftengine#slotFree`
- `internal/driftengine#eventually`

**After:**
- `2-drift-rig`
- `3-drift-step-rules`

**Intent:**
Make `TestRunCapture` the one `tier1` capture flow and `TestRunCompare` the one `tier1` compare flow (D4), each a table over the `tier1` rig card 2 made.

- Each flow covers success, failure, a timeout's tree kill, a held lock and a held slot as rows:
  - capture: a command writing a file passes; a non-zero exit fails naming its last lines; a command past the timeout has its tree killed and fails; a capture lock held past `LockRetry` refuses; with the only slot held the capture reads active and holds no capture lock;
  - compare: exit 0 passes; a non-zero exit fails; a shortened timeout kills the tree and fails; a marker held past `LockRetry` refuses; the marker reads held while the run waits for a slot.
- A held-lock or held-slot row asserts drift's own outcome, its wait or its refusal, never the lock's or the slot pool's semantics (D4).
- `TestCaptureCurrent` drives `CaptureCurrent`, another entry point than `RunCapture`, so its cases become rows of `TestRunCapture` whose entry field names `CaptureCurrent`: concurrent current captures each writing their own directory, a held capture lock waited for through `Sleep` from one second doubling, the current capture inside a gate's slot with a second one waiting, and its failing-command rows, each kept where no other row reaches its branch.
  `TestFailedCaptureError`'s table becomes rows asserting the failure text's shape.
  Both tests are then deleted.
- Each flow keeps one row per wiring the rules of card 3 leave out: a missing dir refused before the command starts, a relative dir joined onto the worktree root, and, for capture, one backup row (an existing baseline moved to `.1` with its metadata) and the row clearing the metadata dir beside an empty baseline, a branch that removes records and so keeps its row.
  The rest of the dir table goes as a re-check of `gateslot`'s resolution (D5), and the other backup subtests go, their numbering now rows of `TestStepRules`.
- The repeated skip-file and tenter-cannot-start cases of the two files become one row in each flow.

The flows stay `tier1`, the lowest tier a spawned capture command runs in.

**ImpactSummary:** Test-only inside `internal/driftengine`'s two `tier1` files: two tests become flow tables and two are deleted into their rows; no production file or other package changes.
