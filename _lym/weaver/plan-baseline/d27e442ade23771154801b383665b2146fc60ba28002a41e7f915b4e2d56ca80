# Card 1 — dobby-chase-rules

**Create:**
- `plan:internal/dobbyengine#chaseMove` -> `type chaseMove struct`
- `plan:internal/dobbyengine#nextChaseMove` -> `func nextChaseMove(stop knockOffStop, stall StallState, now time.Time, chaseAfter time.Duration, sleeps []pauserecord.Interval) chaseMove`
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

- `nextChaseMove` holds only the decisions `daemon.chaseStall` (`knockoff.go:611`) takes ahead of every effect,
  from the stop, the stall's `Kind`, `HeldAt`, `ChasedAt`, `LastChasedAt`, `LiftedAt`, `Since`, `Chases` and `PostedAt` fields, the chase interval and the machine sleeps.
  Its `chaseMove` answers hold (`HeldAt` set, or a stall not yet chased whose `stallElapsed` from `Since` or `LiftedAt`, the later, is under `chaseDue`),
  first chase, with whether `piecerTakesStall` holds, or chased.
  A chased stall's answer holds two separate booleans, post due (`PostedAt` zero and `postDue`) and chase again due (the time since `lastChase` at or past the interval).
  It calls the pure pieces that exist (`stallElapsed`, `chaseDue`, `postDue`, `lastChase`, `chaseCount`, `piecerTakesStall`).
  `daemon.chaseStall` keeps the rest in today's order, outside the function:
  for a first chase the line, `nudgeFirst` with its waiting return, `offerPiecer`, and the `sendOrch` fallback with its `ErrNoOrchStrand` rule;
  for a chased stall the `d.piecerInFlight(slug, stall.Key)` check ahead of acting on the answer, then `postStall`, then the orch resend, then `chaseAgain`.
  The resend keeps its own condition in the method (`PostedAt` set and `OrchSentAt` zero), since it reads what `postStall` just wrote.
  `paused` is not a parameter: only `nudgeFirst` uses it.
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
