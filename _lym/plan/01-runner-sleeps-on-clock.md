# Card 1 — runner-sleeps-on-clock

**Edit:**
- `internal/shuttleengine#inputSleep`
- `internal/shuttleengine#requireReadyAgentPane` -> `func requireReadyAgentPane(reed ReedOps, engine Engine, clock Clock, guid string) error`
- `internal/shuttleengine#playInputs` -> `func playInputs(reed ReedOps, clock Clock, guid string, inputs []PaneInput) error`
- `internal/shuttleengine#playInputsSent` -> `func playInputsSent(reed ReedOps, clock Clock, guid string, inputs []PaneInput) (int, error)`
- `internal/shuttleengine#guardedInterrupt`
- `internal/shuttleengine#clearRestoredPrompt`
- `internal/shuttleengine#closeRewindPicker`
- `internal/shuttleengine#Runner.Inject`
- `internal/shuttleengine#Runner.AcceptStartupGate`
- `internal/shuttleengine#typeVerified`
- `internal/shuttleengine#awaitIdleSession`
- `internal/shuttleengine#clearStrayCharacter`
- `internal/shuttleengine#dismissPicker`
- `internal/shuttleengine#clearBoxBeforeCommand`
- `internal/shuttleengine#sendSequence`
- `internal/shuttleengine#clearUnlandedText`
- `internal/shuttleengine#Run.checkLivenessTick`
- `internal/shuttleengine#stubInputSleep`
- `internal/shuttleengine#TestWait_DeadlineNotice`
- `internal/shuttleengine#TestGateList_FinalArrivalAtFailingPassOnCapEntry`
- `internal/shuttleengine#runGateList`
- `internal/shuttleengine#TestAttachGated_Pending`
- `internal/shuttleengine#newPendingFixture`
- `internal/shuttleengine#TestGate_FailsOnceThenPassesOnNextTurn`
- `internal/shuttleengine#TestGate_SendFailsMidLoop_EndsLoopWithAttemptsSoFar`
- `internal/shuttleengine#TestGate_RepromptToGoneStrand`
- `internal/shuttleengine#TestGate_DeadlineExpiresBetweenAttempts`
- `internal/shuttleengine#TestRun_Wait_ReplyHold_ReleaseOfAFailingGateRepromptsOnce`
- `internal/shuttleengine#TestRun_Interrupt_PlaysEscape`
- `internal/shuttleengine#TestGuardedPickerClose`
- `internal/shuttleengine#TestRun_InterruptAndSend_RefuseAgentlessShellPane`
- `internal/shuttleengine#TestRun_Send_ConcurrentSendsTypeInSequence`
- `internal/shuttleengine#TestWait_GatedShellNudge`

**Uses:**
- `internal/shuttleengine#Clock`
- `internal/shuttleengine#Runner.SetClock`
- `internal/shuttleengine#fakeClock`
- `internal/shuttleengine#newFakeClock`
- `internal/shuttleengine/doc.go`

**Intent:** Put the runner's send settles and pane probes on the clock `Runner.SetClock` sets, as D3 decides, so a replay's clock skips them.
`requireReadyAgentPane`, `playInputs` and `playInputsSent` take a `Clock` parameter and sleep through `clock.Sleep` where they called the package var `inputSleep` today:
the probe interval between capture attempts, and each input's `SettleMS` after it is sent.
`inputSleep` is deleted, which also ends a package-level time var that `PATTERN-test-speed`'s "Time is injectable" rule forbids.

Each caller passes the clock it already holds, and no caller is re-signed:
`guardedInterrupt`, `clearRestoredPrompt` and `closeRewindPicker` pass their `clock` parameter;
`Runner.Inject` and `Runner.AcceptStartupGate` pass `r.clock`;
`typeVerified`, `awaitIdleSession`, `clearStrayCharacter`, `dismissPicker`, `clearBoxBeforeCommand`, `sendSequence` and `clearUnlandedText` pass `sc.clock` (the `sendContext` field `send.go` declares);
`Run.checkLivenessTick` passes `run.clock`.
The search `grep -n "requireReadyAgentPane(\|playInputsSent(\|playInputs(" internal/shuttleengine/*.go` found every call, and no test file calls the three helpers.
`guardedInterrupt` keeps a nil-free contract: every caller already hands it a non-nil clock, and a Runner built by `NewRunner` or `NewDetachedRunner` holds `realClock{}`, so production pacing is unchanged.

The tests that swapped `inputSleep` through `stubInputSleep` set a fake clock instead, and `stubInputSleep` is deleted.
The search `grep -n "stubInputSleep(t)" internal/shuttleengine/*_test.go` found every caller; the enclosing members are the test and helper glyphs this card lists.
Each one sets `newFakeClock(...)` on its runner with `Runner.SetClock` before it starts or attaches a run, or keeps the fake clock it already sets, so the settles and probes return at once and advance the fake time.
A test whose run's clock already is a fake keeps its assertions; a settle now advances that fake time, so an assertion on the fake clock's reading across a send counts the settle too, and the card adjusts any such reading it finds.
The tests no longer touch process-global state, so each one, and each row the comments at `deadline_test.go`, `replyhold_test.go` and `run_test.go` call serial for this reason, takes `t.Parallel` and loses that comment.
Two of them gain the assertion that the sleeps reach the clock, so a helper that kept a real sleep fails:
`TestRun_Interrupt_PlaysEscape` asserts its fake clock's `Now` advanced across the interrupt by at least the sum of the played inputs' `SettleMS`;
`TestRun_InterruptAndSend_RefuseAgentlessShellPane`, whose pane never classifies ready, asserts the fake clock advanced by two `agentPaneProbeInterval`s, one between each of the three capture attempts.
The tests stay `tier0`; the change adds no test and removes real sleeps, so it adds 0 seconds to one `tier0` run.

**ImpactSummary:** Three unexported helpers re-signed, their 15 in-package callers pass a clock they already hold, and 14 tests move from the package var to the runner's fake clock; no export changes.
