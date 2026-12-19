# Card 7 — landingcore-guard-premerge-align

**Create:**
- `internal/landingcore/guard.go`
- `internal/landingcore/guard_test.go`
- `internal/landingcore/aheadalign.go`
- `internal/landingcore/aheadalign_test.go`
- `internal/landingcore#LockWaitFacts`
- `internal/landingcore#LockWaitAnswer`
- `internal/landingcore#LockWait`
- `internal/landingcore#PreMergeFacts`
- `internal/landingcore#PreMergeStep`
- `internal/landingcore#NextPreMergeStep`
- `internal/landingcore#AheadAlignFacts`
- `internal/landingcore#AheadAlignStep`
- `internal/landingcore#NextAheadAlignStep`
- `internal/landingcore_test#TestLockWait`
- `internal/landingcore_test#TestNextPreMergeStep`
- `internal/landingcore_test#TestNextAheadAlignStep`

**Edit:**
- `internal/landingshed#parentGuard.ensure`
- `internal/landingshed#lockWaitKind`
- `internal/landingshed#preMerge.clear`
- `internal/landingshed#RunAheadAlign`
- `internal/landingshed#aheadAlignSession.check`

**Extends:**
- `internal/landingcore/doc.go`

**Uses:**
- `internal/landingshed/doc.go`
- `internal/landingshed#CheckRealignReport`
- `internal/landingshed#ParseRealignReport`

**After:**
- `2-landingcore-finalize-steps`

**Intent:**
Move the parent guard, pre-merge and guarded-row choices and ahead-align's run decisions (D2's last two bullets) into `internal/landingcore`.
`internal/parentlock`'s own rules (acquire, pause, liveness) stay there and are read as facts.

- `LockWait` holds `parentGuard.ensure`'s answers (paused: the reason, worded apart for an empty holder slug, with the paused error; unreadable: the reason naming `lym batten lock release`; any other error is returned),
  `lockWaitKind` (zero owner is the lock queue, else the parent lock) and the pause read's rule that a read error counts as not paused.
  These are the choices `guardedrows_test.go`'s tests reach through the guarded rows' lock wait.
- `NextPreMergeStep` holds `preMerge.clear`: none is free; a parked merge-in of the same parent stops the session and aborts;
  a parked merge of another verb or source, a non-fabric merge, and a failed abort or stop are stuck, each with its way forward.
- `NextAheadAlignStep` holds `RunAheadAlign`'s and `aheadAlignSession.check`'s decisions: no seats is an error; a spent record starts fresh; an undecodable record halts;
  a start failure restores the record and is transient; a pass removes the record; a turn's check passes on no problems, ends terminal at the turn cap, else charges a turn;
  and the failure text joins the last problems with the session reference. `CheckRealignReport` and `ParseRealignReport` stay with their tier0 rows; their answers are facts here.

Each function has one tier0 table, `guard_test.go` and `aheadalign_test.go` both tier0 in package `landingcore_test`, with literal expected values.
`landingshed` keeps the lock store calls, the merge-state read, the session stop, the abort, the seat run and the record file I/O where they are; no `Deps` field changes.
No new test uses `fakeFixerSeats` (D4).
A new paragraph in `internal/landingcore/doc.go` names the family.
The three new tier0 tests add under 0.2 seconds to one tier0 run.

**ImpactSummary:** Guard, pre-merge and ahead-align functions inside landingshed call the core with unchanged signatures; `RunAheadAlign`'s exported signature and its callers stay.

**Commit:** 7: Move the parent guard, pre-merge and ahead-align choices into internal/landingcore
