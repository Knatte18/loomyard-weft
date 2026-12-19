# Card 4 — sheddriver-loop-flow

**Edit:**
- `internal/sheddriver#TestGoDriver_Settle`

**Uses:**
- `internal/sheddriver#Deps`
- `internal/sheddriver#driveEnvelopeJSON`
- `internal/sheddriver#driveStatusFor`
- `internal/sheddriver#TestGoDriver_Wait`

**After:**
- `3-sheddriver-wake-rule`

**Intent:** Reshape `TestGoDriver_Settle` into the package's one loop flow table over the rig (D4), still `tier0`.
It keeps its name, and its doc comment says it is the loop flow: each row runs `Run` over fake seams and asserts what the loop does.

Rows it keeps or adds, each asserting the seam calls in order, the settle records the loop appends, and what a hand-back leaves on disk:
a re-step of a transient failure; a tackler call; an arbiter call; a hand-back;
a network-failure wait under its wait record, with the doubling waits and the wait record's content;
a pause hold; a hand-over to a newer build, asserting its notice, the lock release and the spawn order;
and a hand-over whose successor spawn fails.

It holds one row per optional group or closure on `Deps` that the driver wires today, `Wait` excepted, each left nil:
`Arbiter`, its `JudgesFirst` and `BudgetEscalation` closures, `HandOver`, `Tamper`, `RecordSettlement`, `CommitRecords`, `WriteFrictionNote`, `Watched`,
`StartCheck`, `HandsBack`, `TransientLandingHalt`, `CompletedWake`, `RecordHalt` and `BoardSync`.
Each nil row drives a stop that a wired group would act on and pins that the loop meets the later rows unchanged: the same calls minus the nil group's, as `PATTERN-shed-driver` states.
`Wait` is excepted because `TestGoDriver_Wait` holds it.

Rows whose outcome `decideDrive`, `repairCount`, `lastRestepAt` or `wakeRestarts` decides leave this table: card 3 gave each its row in `TestDecideDrive` or `TestWakeRestarts`.
Every other row stays, since its outcome is an effect of the loop that no rule table holds:
the consume, guard-refusal and tamper rows; the wait rows for an ended context, a stale wait record and an orch goto during the wait; the tackler-to-arbiter hand-offs and hand-backs;
the notify, watched and commit-list rows; the arbiter notes; the restart with an open attempt; the newer-board-copy hand-over rows; the recheck rows; and the start-check rows.
The inline envelope and status closures at the test's head give way to the rig's builders where one builds the same envelope or status.

The test stays `tier0`; the nil rows add about 0.5 seconds to one `tier0` run, and the dropped rows take back more than that.

**ImpactSummary:** One test of `internal/sheddriver` changes; no production code and no other package is touched.
