# Card 3 — sheddriver-wake-rule

**Create:**
- `internal/sheddriver/wakerestart.go`
- `plan:internal/sheddriver#wakeFacts` -> `type wakeFacts struct`
- `plan:internal/sheddriver#wakeRestarts` -> `func wakeRestarts(facts wakeFacts) bool`
- `plan:internal/sheddriver#TestWakeRestarts` -> `func TestWakeRestarts(t *testing.T)`

**Edit:**
- `internal/sheddriver#goDriver.facts`
- `internal/sheddriver#TestDecideDrive`

**Uses:**
- `internal/sheddriver/doc.go`
- `internal/sheddriver#lastRestepAt`
- `internal/sheddriver#repairCount`
- `internal/sheddriver#decideDrive`
- `internal/sheddriver#wakeRestartGap`

**Intent:** Move the wake-restart decision out of the driver's facts step into a pure function (D2), and give the settle cases that `decideDrive` and its fact functions decide their rows.

`internal/sheddriver/wakerestart.go` (new) declares `wakeFacts` and `wakeRestarts`.
`wakeFacts` carries the repair count, whether a completed-wake stamp was found, the stamp, the stamp read's error, and the last counted re-step with whether one exists.
`wakeRestarts` returns true when the count is above 0, the read did not fail, a stamp was found, a counted re-step exists,
and the stamp is at least `wakeRestartGap` past that re-step.
It makes no gate, verify-tree, git or file call, and holds no duration literal: `wakeRestartGap` stays declared in `internal/sheddriver/driverules.go`.

In `goDriver.facts` the `CompletedWake` read stays where it is, on its branch where the repair count is above 0 and the closure is wired, after `ReadSettleRecords` and before the `BoardSync` fact.
The warning on a failing read stays in `facts`.
`facts` fills `wakeFacts` from the read and from `lastRestepAt(records, key)`, and sets `RepairCount` to 0 when `wakeRestarts` says so.
No seam call, read or write moves to another branch or order; `drive.go` loses only the comparison.

`TestWakeRestarts` is a `tier0` table, `t.Parallel`, about 0.1 seconds added to one `tier0` run.
Each row builds settle records, a stop key and the stamp read's three results;
the test takes the last re-step from `lastRestepAt` over the row's records and the count from `repairCount`,
asserts `lastRestepAt`'s time and found flag against the row's literals, then asserts `wakeRestarts` against the row's literal.
Its rows are the no-stamp, eleven-minute, five-minute, second-crash and failing-read cases of `TestGoDriver_Settle`,
a row where a re-step made for the run's next driver (`ResumeStop`) sets no date, and a row where the newest counted record wins over an older one,
with the stamp at least `wakeRestartGap` past the older record and less past the newer, so a wrong pick flips the answer too.

`TestDecideDrive` gains a row for each `TestGoDriver_Settle` case whose action `decideDrive` decides and that no row of it holds yet,
read case by case from that test's table: the done, busy, paused, awaiting, transient, budget, resume-returned, judges-first, awaiting-arbiter, hand-over, not-binary-eligible and landing-halt cases,
and through its `records` field the repair-count cases: the third reinvoke, the reinvoke re-step, and re-steps marked `ResumeStop` not counting.
A row whose stop class and facts an existing row already holds is not added again.
Its doc comment stays true.

The wake block in `goDriver.facts` keeps its line count, with the warning and the `wakeRestarts` call in one `if`/`else if` chain.
`internal/sheddriver/drive.go` stays at 1035 lines, so its `fileLengthRatchet` entry stands.

**ImpactSummary:** One method of the driver loop calls a new pure function; behaviour, seam order, the wait-file guard's view of `drive.go` and its line count are unchanged.
