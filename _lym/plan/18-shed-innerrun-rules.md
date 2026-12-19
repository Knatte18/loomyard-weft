# Card 18 — shed-innerrun-rules

**Create:**
- `plan:internal/battenshed#restepFacts` -> `type restepFacts struct`
- `plan:internal/battenshed#restepAction` -> `type restepAction int`
- `plan:internal/battenshed#binaryRestepAction` -> `func binaryRestepAction(f restepFacts) restepAction`
- `plan:internal/battenshed#awaitingFacts` -> `type awaitingFacts struct`
- `plan:internal/battenshed#awaitingAction` -> `type awaitingAction int`
- `plan:internal/battenshed#awaitingActionOf` -> `func awaitingActionOf(f awaitingFacts) awaitingAction`
- `plan:internal/battenshed#resumeFailure` -> `type resumeFailure int`
- `plan:internal/battenshed#resumeFailureEnd` -> `func resumeFailureEnd(kind resumeFailure) (retry, hold bool)`
- `plan:internal/battenshed#doneAction` -> `type doneAction int`
- `plan:internal/battenshed#doneActionOf` -> `func doneActionOf(known, alive, seenRead bool, seen, now time.Time, grace time.Duration) doneAction`
- `plan:internal/battenshed#respawnFacts` -> `type respawnFacts struct`
- `plan:internal/battenshed#respawnStep` -> `func respawnStep(f respawnFacts) (respawns int, capped bool)`
- `plan:internal/battenshed#stopHoldFacts` -> `type stopHoldFacts struct`
- `plan:internal/battenshed#stopHoldEligibleOf` -> `func stopHoldEligibleOf(f stopHoldFacts) bool`
- `plan:internal/battenshed#TestInnerRunRules` -> `func TestInnerRunRules(t *testing.T)`

**Edit:**
- `internal/battenshed#innerRunProducer.binaryRestep`
- `internal/battenshed#innerRunProducer.awaitingStep`
- `internal/battenshed#innerRunProducer.resumeAwaitingChild`
- `internal/battenshed#innerRunProducer.doneStep`
- `internal/battenshed#innerRunProducer.Call`
- `internal/battenshed#innerRunProducer.eligibleStopHold`

**Uses:**
- `internal/battenshed#parseDecisionActed`
- `internal/battenshed#resumeRestepOwed`
- `internal/battenshed#StopHold`
- `internal/battenshed#respawnCap`
- `internal/battenshed/doc.go`

**Intent:**
Move the inner run's re-step, awaiting, done-wait, respawn-cap and stop-hold decisions out of the producer's seam calls into pure functions (D1), in a new production file `internal/battenshed/innerrun_rules.go`.
`innerrun.go` is on the ratchet of `cmd/lym/filelength_test.go` and may only shrink: each method keeps its reads and effects, so the file gets shorter.

- `binaryRestepAction` is the decision of `innerRunProducer.binaryRestep`: skip a landing halt, skip a child with a driver, skip a build that did not change, skip a stop already re-stepped for this build, give up past `binaryRestepAttemptCap`, or re-step.
  `restepFacts` holds the answers the method reads through `DriverStrand`, `ChildBuildChanged`, `ChildDirtyPaths` and the marker; a failed read stays a skip with its warning in the method.
  The resume re-step's rule is `resumeRestepOwed`, already pure, and gets no new function.
- `awaitingActionOf` is the arm of `innerRunProducer.awaitingStep`: no decision hands off, a decision already acted on at the same history length waits as delivered, a decision acted on at another length or under the old marker layout gives the reapprove hint, and any other decision resumes the child once.
  `awaitingFacts` holds whether a decision is read, its identity, the parsed acted marker (`parseDecisionActed`) and the history length.
- `resumeFailureEnd` is how `innerRunProducer.resumeAwaitingChild` ends a refused resume: a child not parked or a busy driver retries at the next probe, a child owned elsewhere holds, and any other error is a hard error.
  The method maps the error to a `resumeFailure` before the call.
- `doneActionOf` is the done wait of `innerRunProducer.doneStep`: a known dead driver finishes, a wait past the grace finishes with a warning, an unparseable done-seen marker restarts the grace, and otherwise it waits.
  A liveness read error reads as live in the method, as today.
- `respawnStep` is the respawn cap of `innerRunProducer.Call`: the count resets on a state other than running and on progress, and a count at `respawnCap` stops respawning.
- `stopHoldEligibleOf` is the eligibility of `innerRunProducer.eligibleStopHold`: a blocked or awaiting run, a readable arbiter stop, and one hold per episode; the hold's own span stays `StopHold`, already pure.

Behaviour does not change.

`TestInnerRunRules`, `tier0`, is one table test with one subtest per function.
Its rows carry the cases of the binary re-step tests (`TestInnerRun_BinaryChangeRestepsADriverlessGoChild`, `TestInnerRun_BinaryChangeSkipsALandingHalt`),
the awaiting tests (approval once, the reapprove hint after a resume and under the old layout, a rejection, a refused resume),
the done-wait tests (live driver, liveness error, past the grace, unparseable marker), the respawn-cap subtests of `TestInnerRun_RespawnCapStopsWithoutProgress`, and the eligibility scenarios of `TestNotice_EligibleStopHold`.
It adds about 0.1 s to one `tier0` run.

**ImpactSummary:** six producer methods of `internal/battenshed` call new pure rules; no signature change, no caller outside the package, and `innerrun.go` shrinks.
