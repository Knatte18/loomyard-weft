# Card 13 — shedengine-goto-rows

**Create:**
- `plan:internal/shedengine#TestGotoAdmitted` -> `func TestGotoAdmitted(t *testing.T)`

**Uses:**
- `internal/shedengine#gotoAdmitted`

**After:**
- `10-shedengine-rig`

**Intent:** Give goto admission, whose decision already sits in the pure `gotoAdmitted`, its table (D2); no production code changes.

`TestGotoAdmitted` is a `tier0` table in `internal/shedengine/goto_test.go`, `t.Parallel`, adding about 0.05 seconds to one `tier0` run.
Each row builds a producer list and a `Status` and asserts the reference row and the admitted rows in list order:
a paused, a blocked and a failed run whose current producer names a row admit that row and every row before it;
an awaiting run admits only the rows strictly before it;
a current producer naming no row takes the latest history entry naming one, and admits its routed row after a Done, a skip, a Stuck and a reroute;
a history naming no row admits the first row; an empty producer list admits none.
The goto verb tests that reach these branches through a status file stay for the cut card to judge.
