# Card 12 — shedengine-resume-rule

**Create:**
- `internal/shedengine/resumerules.go`
- `plan:internal/shedengine#resumeMarks` -> `func resumeMarks(cur Status, nextHistory []HistoryEntry, markResume bool, resumedBy string) (Status, []HistoryEntry)`
- `plan:internal/shedengine#resumeWriteDue` -> `func resumeWriteDue(state State, started bool) bool`
- `plan:internal/shedengine#TestResumeMarks` -> `func TestResumeMarks(t *testing.T)`
- `plan:internal/shedengine#TestResumeWriteDue` -> `func TestResumeWriteDue(t *testing.T)`

**Edit:**
- `internal/shedengine#Shed.persistMarked`
- `internal/shedengine#Shed.stepLocked`

**Uses:**
- `internal/shedengine/doc.go`
- `internal/shedengine#resumableHalt`

**After:**
- `11-shedengine-outcome-rule`

**Intent:** Move the resume mapping from a halted state into pure functions (D2).

`internal/shedengine/resumerules.go` (new) declares two functions.
`resumeMarks` holds the pending-label rule `persistMarked` applies inside its `UpdateJSON` closure today:
a pending label goes onto the verdict's new history entry, never onto a skipped entry, and is then cleared;
a marked resume records `resumedBy` as the pending label only over a blocked, failed or awaiting status with no label pending.
It returns the updated status and history and clones the history before it changes an entry, as today.
`resumeWriteDue` holds step 3b's condition in `stepLocked`: the resume write is due when the state read is not running or the run has not started.

`persistMarked` calls `resumeMarks` at the same point of its closure, before the other fields are set; `stepLocked` calls `resumeWriteDue` where the condition stands.
Neither function makes a file call; the read, the write and the `CommitStatus` call keep their order.

Both tests are `tier0` tables, `t.Parallel`, about 0.05 seconds each in one `tier0` run.
`TestResumeMarks` rows: a pending label moves onto a done entry; a skipped entry keeps the label pending; a marked resume over blocked, failed and awaiting sets the label;
a resume from paused sets none; an existing label stands; an unmarked write sets none.
`TestResumeWriteDue` rows: running and started is not due; each halted state is due; running but not started is due.

**ImpactSummary:** Two methods of `Shed` call new pure functions; the status file's contents and write order are unchanged; no other package is touched.
