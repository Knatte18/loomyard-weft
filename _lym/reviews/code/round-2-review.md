---
verdict: APPROVED
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: decision
    location: internal/tendercli/runintents.go:36
    summary: lym tender resume of a parked run that a pause intent holds sets the pause aside, reads Parked and refuses with the parked way forward, so the pause cannot be lifted while the run is parked, and the way forward's dobby resume never comes while the pause covers it; D6's list of verbs that set Park aside leaves tender resume out
    fix: "The parent chooses one of two. Either accept the gap: a paused parked run is unpaused only after a goto or a cancel clears its mark, and the code stays as it is. Or add Park: true to resumeAside in internal/tendercli/runintents.go, with a row in the tender resume test over a parked, pause-intent run that wants the lift to go through, which widens D6's list of verbs that set the park aside. Read this round: resumeAside at internal/tendercli/runintents.go:36 still reads runfsm.Aside{Pause: true, UnfinishedCancel: true, ShedPause: true, PushOwed: true, Hold: true}, with no Park."
  - id: F2
    carries: F8
    severity: LOW
    class: decision
    location: internal/loomcli/gotoresume.go#clearParkMarkAfterGoto
    summary: A plan-ahead record that does not decode fails every goto after its move with the way forward 'run the same goto again', which can never succeed; this holds for an undecodable working record and, through committedPlanAhead in internal/pairteardown/parkmark.go, for an undecodable committed record beside a clean working one, and TestParkedGoto_OverRealHub asserts that text for the working-record case
    fix: "The parent chooses one of two. Either accept that D6's 'the same goto again' stays the way forward even for an undecodable record. Or give the decode failure its own way forward, one that repairs the record through a lym verb, in clearParkMarkAfterGoto in internal/loomcli/gotoresume.go, matching state.ErrDecode, which loomshed.ParsePlanAhead now wraps and state.ReadJSON returns; change the corrupt-record row of TestParkedGoto_OverRealHub to assert it. No such repair verb was found in this review."
prior:
  - id: F1
    status: resolved
    answer: cancelAside now sets Park, and TestCancelVerdict's ParkedRunActs row drives the real cancelVerdict, which hubCancelDeps' Verdict seam calls over pairteardown.ReadRun; without Park, Judge derives Parked and the row fails.
  - id: F2
    status: open
    answer: Held by the parent, and no added entry settles it; resumeAside is unchanged.
  - id: F3
    status: resolved
    answer: "The rebuttal holds: DependencyAwait parks only while MergedTip is empty and unparks before it merges (internal/loomshed/dependencyawait.go), so a mark-keyed settle would never run. ClearParkMark now commits a settle that a failed commit left in the working file, and the 'a settle left uncommitted is committed' row pins it."
  - id: F4
    status: resolved
    answer: The 'a parked run whose batten run lock is held is refused as running' row holds shedrun.RunLock of the prime and expects the running refusal with the mark kept.
  - id: F5
    status: resolved
    answer: The harness's producer and passOf reuse one producer for the resume passes, and the subtest wants 2*respawnCap spawns, so a reset on every Call fails it.
  - id: F6
    status: resolved
    answer: The 'a clear left uncommitted is committed' row covers a working record cleared beside a committed mark.
  - id: F7
    status: resolved
    answer: A gone working record beside a committed mark is restored from the committed bytes and then cleared through UpdatePlanAhead; the row with an undeclared key pins both the clear and the kept key.
  - id: F8
    status: open
    answer: Held by the parent, and no added entry settles it.
  - id: F9
    status: resolved
    answer: parkedGotoAdmission holds both locks and returns their release, which shedengine.Goto defers past Admitted; TestGoto_RunningRunRefusedUntilPaused pins one release after Admitted, and TestParkedGoto_OverRealHub checks both locks held inside the hook and free after.
  - id: F10
    status: resolved
    answer: ParsePlanAhead wraps state.ErrDecode and runReader.read reads no mark on it, with a warning; the AParkMarkRecordThatDoesNotDecodeReadsNoParkMark row pins it. No other caller changes behavior on the wrap.
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
    answer: TestStart_ResumeParkedSetsTheParkAsideOnlyForADrivenRun checks c.resumeParked after RunE, TestWire_BuildsLazilyForANonexistentTaskWorktree checks InnerRun.ResumeParked, and TestArmAt_ActRuleSetsAParkAsideOnlyUnderResumeParked judges the armed verdict over a committed park mark.
  - id: F15
    status: resolved
---

### [MEDIUM] tender resume cannot lift a pause on a parked run

**Location:** internal/tendercli/runintents.go:36

**Issue:** Carried from round 1's F2, held by the parent with no added entry settling it.
`resumeAside` sets the pause aside but not the park, so a pause-intent run that is also parked reads `Parked` and the resume refuses with the parked way forward.
The dobby's resume that way forward names skips a run a pause covers, so only a goto or a cancel unblocks it.

### [LOW] An undecodable plan-ahead record makes the goto's way forward a loop

**Location:** internal/loomcli/gotoresume.go#clearParkMarkAfterGoto

**Issue:** Carried from round 1's F8, held by the parent with no added entry settling it.
`ClearParkMark` returns the decode error of the working record, and of the committed one through `committedPlanAhead` when the working record holds no mark.
The goto fails after the move and names the same goto as its way forward, which fails the same way.
The cancel only warns on the same failure, and `ReadRun` reads the run unparked, so a cancel still ends such a run.

## Focus answers

- **Cancel and discard of a parked run.**
  `cancelAside` sets `Park`, and `hubCancelDeps`' `Verdict` seam calls `cancelVerdict` over `pairteardown.ReadRun`, so a parked run passes the verdict at `cancel.go` and reaches `clearRunPhase`, which clears the mark before `FinishCancel` or `RemoveRecords`.
  The discard is the `--remove` cancel's `DiscardTaskBranch`, which runs on the same path.
  `TestCancelVerdict`'s `ParkedRunActs` row drives the real verdict.
  The way forward's verbs act: `lym loom goto` has no act check and admits the parked run, then `lym loom resume` finds it paused with the mark cleared, and the cancel acts.
- **`ClearParkMark` per record state.**
  A working record with a mark is cleared and committed.
  A working record with no mark beside a committed mark (a clear left uncommitted, or a failed commit before a retry) is committed.
  A gone working record beside a committed mark is restored from the committed bytes, cleared and committed.
  A gone working record with no committed mark writes nothing.
  On a goto to Plan-Write, a merged, unsettled record is settled with or without a mark, and a settle left uncommitted is committed on the retry.
  An undecodable record fails the goto, as the carried F2 says.
  This matches the decision record's clear and settle, read with the fixer's F3 rebuttal, which I accept.
- **Goto admission locks.**
  Both the driver lock and batten's run lock are taken by `parkedGotoAdmission` and held until `shedengine.Goto` returns, after the move and `Admitted`.
  A row per lock pins each refusal.
  Since both are held through the move, no batten pass or driver that takes either lock can start between the probe and the write.
- **Respawn cap under `ResumeParked`.**
  The reset runs after `loadMemory` and once per producer, which `wire` builds once per `lym batten run` process, the batten driver running in that process.
  The subtest fails on a reset per Call; `TestWire_BuildsLazilyForANonexistentTaskWorktree` fails if the flag stops reaching `InnerRunDeps`, and `TestArmAt_ActRuleSetsAParkAsideOnlyUnderResumeParked` fails if it stops reaching the verdict's aside.
- **`ReadRun` park read errors.**
  A decode error reads no mark, with a warning, so the cancel goes on and the dobby view reads the run as running.
  Any other read error, here or at origin, fails `ReadRun` naming the park-mark read, which refuses the cancel's verdict probe and drops the run from that view's tick, as every other `ReadRun` input already does.
  I raise nothing new on it: it is no regression of a changed hunk at BLOCKING.

## Rejected

- The committed-bytes write-back in `ClearParkMark` uses `fsx.AtomicWriteBytes` outside `internal/state`.
  It restores bytes verbatim and drops no key, and the rewrite after it goes through `state.UpdateJSON`, so PATTERN-tolerant-records holds.
- Wrapping `state.ErrDecode` in `ParsePlanAhead` changes no other caller: the shed loop's `ErrDecode` branches match the status-file read only, and the Dependency-Await row returns the error unchanged.
