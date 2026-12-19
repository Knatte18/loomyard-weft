# Card 2 — dobby-stall-rules

**Create:**
- `plan:internal/dobbyengine#stopStallFacts` -> `type stopStallFacts struct`
- `plan:internal/dobbyengine#stopStalls` -> `func stopStalls(now time.Time, slug string, facts stopStallFacts) []StallState`
- `plan:internal/dobbyengine#runStallFacts` -> `type runStallFacts struct`
- `plan:internal/dobbyengine#runStalls` -> `func runStalls(now time.Time, slug string, facts runStallFacts) []StallState`
- `plan:internal/dobbyengine#overrunBoundOf` -> `func overrunBoundOf(median PhaseMedianReading, found, held bool) time.Duration`
- `plan:internal/dobbyengine#overrunVerdict` -> `type overrunVerdict int`
- `plan:internal/dobbyengine#judgeOverrun` -> `func judgeOverrun(stood, bound time.Duration, waitUnread, waiting, unread, atWork, chased bool) overrunVerdict`
- `plan:internal/dobbyengine#mediansFresh` -> `func mediansFresh(computedAt, triedAt, now time.Time) (fresh, retry bool)`
- `plan:internal/dobbyengine#TestStallRules` -> `func TestStallRules(t *testing.T)`

**Edit:**
- `internal/dobbyengine#daemon.readStopStall`
- `internal/dobbyengine#daemon.readRunStall`
- `internal/dobbyengine#daemon.overrunBound`
- `internal/dobbyengine#daemon.readRunningStalls`
- `internal/dobbyengine#daemon.timingMedians`

**Uses:**
- `internal/dobbyengine#daemon.readPauseStall`
- `internal/dobbyengine/doc.go`

**Intent:**
Move the stop-stall classification, the run-stall rules and the run-stall thresholds into pure functions (D1), in a new production file `internal/dobbyengine/stallrules.go`.

- `stopStalls` returns the arbiter stall (key `arbiter-<row>-<n>`) and the unsettled-halt stall (key `unsettled-<row>-<hl>-<repeats>`) that `daemon.readStopStall` builds today.
  `stopStallFacts` carries what the method reads first: the orphaned attempt and whether there is one (from `orphanedAttempt`), whether the stop is unstamped, whether a settle is live, the stop reading, and whether the batten run and the driver lock stand.
  A failed seam read stays in the method, which returns `ok=false` before calling `stopStalls`, so no row holds another module's error.
- `runStalls` holds the rules of `daemon.readRunStall`: an orch settle makes a halt stall whose `Since` is the halt's `Modified` time or `now`, a running run with a nonzero `RespawnCap` whose driver is dead makes a driver stall, and a recorded stall carries over or lifts as today.
  `runStallFacts` carries the stop reading, the recorded stalls and whether the driver is alive, which the method maps from the `DriverAlive` seam before the call.
- `overrunBoundOf` is the arithmetic of `daemon.overrunBound`: `max(overrunFactor × median, overrunFloor)`, or `overrunFallback` when the median is missing, thin (`Runs < overrunSampleMin`) or the row is held.
  The method keeps the `RowPhase` seam read and the medians cache and calls it.
- `judgeOverrun` is the overrun branch of `daemon.readRunningStalls`, its checks in the code's order (`runstall.go:178-207`):
  an unread declared wait keeps the recorded stall, a declared wait opens nothing, an unread quiet reading or unjudged work keeps the recorded stall,
  work under way keeps a stall already chased and drops one not chased, so a chased stall is never reopened unchased,
  below `overrunFloor` nothing opens, and at or past the bound the stall opens.
  The method still computes `stood` with `AwakeSince` over the sleeps and pauses, keeps the row sight and the key `overrun-<row>-<hl>`, and acts on the verdict.
- `mediansFresh` is the staleness and retry test of `daemon.timingMedians` against `timingMediansMaxAge` and `timingMediansRetry`.
  Keeping the previous medians after a failed computation stays cache behaviour of the method, proven by the stall chain flow of card 8.

`daemon.readPauseStall` is already pure over its inputs, so it gets no new function and no new test (D1); its cases stay in their test for the package's cut card to judge.
Behaviour does not change.

`TestStallRules`, `tier0`, is one table test with one subtest per function.
Its rows carry the cases `TestKnockOffs_ArbiterStall`, `TestKnockOffs_UnsettledHalt` and `TestKnockOffs_RowOverrunStall` prove today:
the six bound cases of the overrun "Bounds" subtest, a declared wait read and unread, work under way holding off, a chased stall at work kept (`AChasedStallIsNotReopenedUnchased`), a wait that is no work not holding off, medians reused until six hours old, an orphaned arbiter attempt, an unsettled halt with and without a live settle, a halt stall from an orch settle, and a driver stall of a dead driver.
Sleep and pause exclusion, the row sight across a restart and a pause, and the gate and verify thresholds stay in the methods over `AwakeSince` and are steps of the stall chain flow card 8 widens.
It adds about 0.1 s to one `tier0` run.

**ImpactSummary:** five daemon methods call new pure functions; no signature change, all callers inside `internal/dobbyengine`.
