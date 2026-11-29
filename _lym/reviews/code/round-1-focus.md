---
round: 1
focus:
  - "`internal/sheddriver/drive.go`, `run`: the step that is handed an arbiter attempt now defers `closeStop`. Trace every outcome of that step (took, refused, busy, `Step` error, envelope decode or persist failure, driver restart with a resumed attempt) and settle which stop identity is open afterwards and whether the next stop counts under the right one."
  - "`handBackRefusedAttempt`: does the stop rebuilt from `ReadStatus` match the key, identity, class, facts and history entry of the stop the arbiter judged, including after a restart, and when the status has moved on, is unreadable or is absent? Check that each of the board entry's item 1 outputs (recorded facts, `settle:` line, `Awaiting` counted) holds on those paths."
  - "`haltHandedBack` in `stopcount.go` now accepts every class `countsAsHalt` admits. Settle whether any history shape or class combination counts one stop twice (through an `Awaiting` entry and through its stop identity or a lym settle) or counts a stop that is no halt, and whether callers and docs of `CountAtRow` agree with the new rule."
  - "`trackUnreadableFacts` and `settleStop`: for each state and outcome a stop can have when `facts` fails (including an identity already tracked, taken over, or left open at another key), does the hand-back carry a class and stamp as the board entry's item 2 asks, and count exactly once at its row?"
  - "`openFoundStop` and `settledStopAt`: can the newest settle record at a `StopKey` belong to a different stop than the one found (the same key recurring after a re-step or resume, a stale-build or lym-settled record, other settle actions)? What is lost or carried wrongly in the derived `RecordedStop` (facts, class, history index), and what do `stopsUnreadable` and `saveStops` do to the record afterwards?"
  - "The unreadable-record fallback when no settle record names the stop, or the settle records are unreadable too: judge it against item 3 of the board entry (derive the identity, or refuse to open one and hand back naming the unreadable record), including whether a halt can still count twice or the unreadable record goes unnamed."
  - "`TestGoDriver_BrokenHaltStores`: an existing row's name, stamp and actions changed, including `halts_at_row` from 1 to 2. Settle whether 2 is the right count for the halts that scenario holds, and whether the change needs a `Loosened-Check:` trailer under the rubric."
  - "Test coverage of the behaviour the diff adds: check the branches of `handBackRefusedAttempt`, `trackUnreadableFacts`, `openFoundStop` and the conditional `closeStop` against the new and existing tests, and check the change description's claim that each new test or row fails on the code before the change."
  - "Check the claims of `_lym/landing/summary.md`, its merge-danger door and blast radius, and the changed comments in `doc.go`, `drive.go` and `stopidentity.go` against what the code does."
---

Seed focus for round 1, drawn from the range's diff and commit message against the board entry in the decision record.
None of these entries is a finding or a verdict.
