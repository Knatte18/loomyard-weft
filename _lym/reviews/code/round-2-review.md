---
verdict: BLOCKING
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: design
    location: internal/shuttleengine/claudeengine/accountenv.go#resolveLaunchAccount
    summary: "A resume whose spec names no usable run directory still resolves its account twice with different inputs under auto: CarryTranscript and CheckResume go through resumeConfigDir(\"\") and launchConfigDir, which pick for activeLaunch{}, while Prepare's resolveLaunchAccount settles the row with the launch's own kind and model, so the transcript can be carried to one account and the session launched with --resume on another. This still hits every orch resume (internal/orchcli/start.go resumeOrch sets ResumeSessionID and no ResumeRunDir), every PR-Review or sampler record an older build wrote without run_dir, and any record whose run directory was swept"
    fix: "In internal/shuttleengine/claudeengine/accountenv.go, add a field `resume bool` to launchRequest, set it in Claude.Prepare (claudeengine.go, the resolveLaunchAccount call) from the existing `resume` variable. In resolveLaunchAccount, when launch.resume is set and recordedAccountLaunch did not decide (resumeRunDir empty, or its record absent, on `default` or on an unregistered number), resolve with activeLaunch{} in place of launch.session: pass activeLaunch{} to c.unboundAccount on the no-worktree path and to c.settleRow on the told-worktree path. That gives the launch the same pick inputs launchConfigDir (accountenv.go) and the resumeConfigDir fresh path (resume.go, resolveLaunchAccount(launchRequest{})) already use, so the carry, the check and the launch land on one account. Add a row to TestClaude_ResumeFollowsTheRunDirRecord in resume_test.go, or a new subtest beside it, that seeds kind-specific samples so the pick for the launch's kind differs from the pick for no kind, runs CarryTranscript and CheckResume with an empty runDir and then Prepare with ResumeSessionID set and no ResumeRunDir, and asserts the run directory's account.json names the account the transcript was carried to. Unverified: that no usage reading or ledger write between the carry and Prepare flips the pick, a residual risk launchConfigDir's doc comment already accepts; and how the sample log is seeded for a kind-specific rate (forecast_test helpers not read)."
  - id: F2
    carries: F3
    severity: MEDIUM
    class: scope
    location: internal/battencli/accountpick.go#AdmitTaskStart
    summary: "Dobby still reserves with an empty kind and model (`keeper.ReserveAccount(\"\", \"\")`), while D10 asks that the reservation record the kind and model of the run's first row and that the admission rate the session by them; no added entry records the departure, and summary.md's design-decision line does not amend D10"
    fix: "Two choices. Accept the gap: leave AdmitTaskStart as it is, which needs an Added after Discussion entry amending D10 so dobby reserves with no kind or model and the admission rates by the account's own measurements. Or build what is missing: a reader that resolves a task's first row name and model key before its run starts (the round-1 fixer found none in shedrecipe, beamcli, dobbyengine or battencli), handed to AdmitTaskStart through Deps.AdmitStart's caller in internal/beamcli/dobbydeps.go, and pass both to keeper.ReserveAccount in place of the empty strings."
  - id: F3
    carries: F10
    severity: LOW
    class: decision
    location: internal/shuttleengine/claudeengine/sessionledger.go#recordLaunch
    summary: D10 says the launch's first status line call removes the reservation; the code removes it only at the first call that carries activity, a departure summary.md names as a design decision with no added entry
    fix: "Two choices for the run's parent: accept the departure with an Added after Discussion entry (a taken reservation is renewed at the take and is not double-counted while the launch's ledger entry has no activity), or have recordLaunch delete `ledger.Reservations[launch]` on every stamp, not only when entry.LastActivity is set."
  - id: F4
    carries: F13
    severity: LOW
    class: design
    location: internal/dobbyengine/starts.go#startReady
    summary: "clearStaleAccountWaits runs only after the candidate loop, so a tick that returns early (catch-up owed, beam.max_runs 0, or holdReadyBeam) leaves every recorded AccountWait in place; the view and overview then show 'waits on account room' for a task the ready hold, the catch-up or max_runs 0 holds, and startReady's doc comment, 'A task that is not asked in a tick has its recorded account wait cleared', is false for those ticks"
    fix: "In internal/dobbyengine/starts.go startReady, clear every recorded account wait on each of the three early returns: before `return nil` after `if d.catchUpOwed`, after `if cfg.MaxRuns == 0` and after `if d.holdReadyBeam(ctx, tasks)`, read the record with `ReadState(d.geom.StatePath)` and call `d.clearStaleAccountWaits(state.Starts, nil)` (a nil asked map reads false for every slug), returning a ReadState error as the later read does. Add a subtest to TestStartReady_AccountAdmission beside the beam.max_runs one: record the wait with a refusal, then set h.fake.maxRuns to 0 and tick, and assert Starts[\"a\"].AccountWait is nil. Unverified: whether passHarness's fake config takes MaxRuns 0 without other side effects (only the maxRuns field use in the existing subtest was read)."
prior:
  - id: F1
    status: open
    answer: The PR-Review and sampler records now carry RunDir and pass it while the directory exists, which closes the case for sessions this build started. The resume without a usable run directory still picks twice with different session inputs, so the finding is carried as F1 at the account resolution that fixes it.
  - id: F2
    status: resolved
    answer: docs/overview.md names claude.pacing.target, rate_span, minimum_active_time, fallback_cap, horizon and weights in full.
  - id: F3
    status: open
    answer: Deferred with no added entry amending D10; carried as F2 with both choices.
  - id: F4
    status: resolved
    answer: No text in internal, docs or cmd still says a new auto worktree takes or gets an account; every site the finding listed reads a fresh auto session.
  - id: F5
    status: resolved
    answer: TwoAdmissionsThatInterleaveOnOneAccountAdmitNoMoreThanTheForecastAllows runs both ReserveAccount calls in goroutines on one machine directory with fallback_cap 1 and account 1 alone, and asserts exactly one admission and one reservation in the ledger.
  - id: F6
    status: resolved
    answer: The open-reservation row now runs a second fresh Prepare and asserts its status line holds its own launch id and never the reservation id, and TestPrepare_ResumeLeavesTheWorktreesReservationOpen pins that a resume leaves an open reservation untaken. The rebuttal on the resume case holds.
  - id: F7
    status: resolved
    answer: summary.md's Merge danger reads Door one-way and Blast radius runs.
  - id: F8
    status: resolved
    answer: claudeengine's doc.go now says ReserveAccount runs a pick and records it in the session ledger, and writes no row.
  - id: F9
    status: resolved
    answer: docs/overview.md now says a usage-limited auto session switches to the first other unblocked, logged-in account of the forecast order and waits for the reset when there is none, as SwitchAccount does.
  - id: F10
    status: open
    answer: Held by the parent and no added entry settles it; carried as F3.
  - id: F11
    status: resolved
    answer: SwitchAccount writes the row under updateAccountFile first and calls writeLaunchedAccount only after it succeeds.
  - id: F12
    status: resolved
    answer: resolveLaunchAccount joins releaseReservation into the error when the final accountLaunch fails with a taken reservation.
  - id: F13
    status: open
    answer: clearStaleAccountWaits now clears waits of tasks not asked within a tick that reaches the loop, but the early returns of startReady skip it; carried as F4.
  - id: F14
    status: resolved
    answer: The first subtest of TestStartReady_AccountAdmission no longer builds a view; it asserts the start record's AccountWait, and TestBuildView's row keeps the view assertion.
  - id: F15
    status: resolved
    answer: admitStart appends the parenthesised forecast to the hold line only when it is not empty.
---

### [BLOCKING] A resume with no usable run directory carries its transcript to one auto pick and launches on another

**Location:** `internal/shuttleengine/claudeengine/accountenv.go#resolveLaunchAccount`

**Issue:** `Runner.checkResume` (`internal/shuttleengine/run.go`) calls `CarryTranscript` and `CheckResume` with `spec.ResumeRunDir`.
With it empty, `resumeConfigDir("")` falls to `launchConfigDir`, whose `decideRow(..., activeLaunch{}, 0)` picks for a session of no known kind.
`Prepare` then calls `resolveLaunchAccount` with `session` set to the launch's kind and model, and `settleRow` picks with that session.
`orderCandidates` rates each account through `rates.rateOf(session, ...)`, which tries the kind-and-model and kind tallies first, so the two picks can order the accounts differently.
Before this change an `auto` row kept its account, so both resolutions agreed; now each picks anew.
The round-1 fix gives PR-Review and sampler records a run directory, but `orchcli`'s `resumeOrch` still resumes with no `ResumeRunDir`, and so does any record an older build wrote or whose run directory was swept.
A resume that lands on an account without the transcript fails to resume the session.

### [MEDIUM] Dobby's reservation carries no kind or model, against D10

**Location:** `internal/battencli/accountpick.go#AdmitTaskStart`

**Issue:** `AdmitTaskStart` calls `keeper.ReserveAccount("", "")`.
D10 says the reservation records the kind and model of the run's first row, by which the forecast rates it.
The launch that takes the reservation later writes its own kind and model onto it, but the admission itself rates an unknown session.
The round-1 fixer found no reader of a task's first row before its run starts, and no added entry amends D10.

### [LOW] The reservation is removed at the first status line call with activity, not the first call

**Location:** `internal/shuttleengine/claudeengine/sessionledger.go#recordLaunch`

**Issue:** D10 has the launch's first status line call remove the reservation, while `recordLaunch` deletes it only once the stamp carries activity.
The parent holds this ruling and no added entry settles it.

### [LOW] A stale account wait survives the ticks where startReady returns early

**Location:** `internal/dobbyengine/starts.go#startReady`

**Issue:** `clearStaleAccountWaits(current.Starts, asked)` runs only after the candidate loop.
The returns for `d.catchUpOwed`, `cfg.MaxRuns == 0` and `d.holdReadyBeam` come before it, so a wait recorded on an earlier tick stays in the start record.
`BuildView` copies it into `WaitingTask.AccountWait`, and `dobbyTaskWait` prints `account room on ...` beside the ready hold.
For a beam set to `beam.max_runs: 0` the stale wait stays indefinitely.

## Focus settled

- Resume account stability: the relaunch, re-prompt and crash-resume paths name the run's own or predecessor's run directory, and PR-Review and sampler resumes now name theirs while it exists; for those paths the carry, the check and `Prepare` read one `account.json`.
  A record on `default` or an unregistered number is resolved once in `resumeConfigDir`, written back, and read by `Prepare`, so it is consistent too.
  The paths with no usable run directory are not consistent (F1).
- Reservation lifecycle: `ReserveAccount` judges and writes under one `updateCacheRecord` hold, and a refusal writes nothing.
  `takeReservation` marks, renews and re-kinds under the lock; `resolveLaunchAccount` releases the reservation when the row settles elsewhere, when `settleRow` fails and when the final `accountLaunch` fails.
  `SwitchAccount` writes the row before the run record and records the pick last.
  A taken reservation whose later `Prepare` steps fail, or whose launch is retried in a fresh run directory, stays counted until it lapses; D10's lapse bounds that, so it is not raised.
- Dobby admission: the reservation records no kind or model (F2).
  The recorded wait matches the view and log on ticks that reach the loop; it goes stale on early returns (F4).
  A seam error after an earlier wait leaves the wait beside the backoff for one tick, and the next tick clears it, so it is not raised.
- Tests: the interleaving subtest runs two goroutines over one machine ledger with a fallback cap of 1 and would fail if the judgment left the lock, as long as the two calls overlap, which their file I/O makes likely.
  The taken-reservation test fails if `takeReservation` stops marking `Taken`, since the second fresh launch would then carry the reservation id.
- Prose: `docs/overview.md` names the pacing keys in full and states the switch as `SwitchAccount` does; the help, doc and view texts say a fresh auto session; `summary.md`'s Merge danger is one-way with blast radius runs, which covers the ledger, record and start-gating changes.
