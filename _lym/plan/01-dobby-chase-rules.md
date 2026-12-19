# Card 1 — dobby-chase-rules

**Create:**
- `plan:internal/dobbyengine#chaseMove` -> `type chaseMove int`
- `plan:internal/dobbyengine#nextChaseMove` -> `func nextChaseMove(stop knockOffStop, stall StallState, now time.Time, chaseAfter time.Duration, sleeps, paused []pauserecord.Interval, piecerTakes bool) chaseMove`
- `plan:internal/dobbyengine#stallSkipped` -> `func stallSkipped(stalls []StallState, i int, unasked bool, unreadKinds []string, waits []ChaseWait, now time.Time) bool`
- `plan:internal/dobbyengine#TestNextChaseMove` -> `func TestNextChaseMove(t *testing.T)`

**Edit:**
- `internal/dobbyengine#daemon.chaseStall`
- `internal/dobbyengine#daemon.knockOffRun`

**Uses:**
- `internal/dobbyengine#coverStall`
- `internal/dobbyengine#chaseWaitStands`
- `internal/dobbyengine/doc.go`

**Intent:**
Move the knock-off chase rules out of the probe tick into pure functions (D1), in a new production file `internal/dobbyengine/chaserules.go`, so `knockoff.go` does not grow.

- `nextChaseMove` holds the decision `daemon.chaseStall` takes today from the stop, the stall's `HeldAt`, `ChasedAt`, `LiftedAt`, `Since`, `Chases` and `PostedAt` fields, the chase interval, the machine sleeps, the pauses and whether the piecer takes the stall:
  every input `chaseStall` (`knockoff.go:611`) takes but its context, slug and the state it mutates.
  It answers one `chaseMove`: hold, nudge first, offer the piecer, post the knock-off, or chase again.
  It calls the pure pieces that exist (`stallElapsed`, `chaseDue`, `postDue`, `lastChase`, `chaseCount`, `slowKind`).
  `daemon.chaseStall` reads its inputs, calls `nextChaseMove` and runs the move's effects as it does today.
- `stallSkipped` holds the skip test of the loop in `daemon.knockOffRun`: an unasked stall, a stall of an unread kind, a stall `coverStall` covers (chase precedence), or a stall a standing chase wait holds (`chaseWaitStands`).
  `daemon.knockOffRun` calls it in place of the inline condition.

The inputs are values of this package's types and `pauserecord.Interval` values the tick already holds (`current.Sleeps`, `knockoff.go:300`).
An `Interval` is a span of two times, the input `pauserecord.AwakeSince` takes, and no row reads or writes a record of `internal/pauserecord`;
a row builds a span from two literal times, so D1's bar on hand-built records of another module is kept.
Behaviour does not change.

`TestNextChaseMove`, `tier0`, is one table over both functions.
Its rows carry the cases `TestKnockOffs_ChasePrecedence` and `TestKnockOffs_ChaseWait` prove today:
each precedence case of the first (a gate stall covering an overrun, a stop stall covering the rest, a lifted hold),
each wait case of the second (a wait standing, a wait run out, a wait of another key),
and the chase timing of `TestKnockOffs_StallChase` (first chase after `chaseAfter`, a sleep not counted, a post due after the chases, a chase again after a post).
It adds about 0.1 s to one `tier0` run.
The narrow tests these rows cover go in the package's cut card, by the redundancy report.

**ImpactSummary:** two daemon methods call new pure functions in their own package; no signature changes, no caller outside `internal/dobbyengine`.
