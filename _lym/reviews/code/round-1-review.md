---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/battencli/cancelcmd.go:510
    summary: "cancelAside does not set Park aside, so lym batten cancel of a parked run judges it Parked and refuses at cancel.go:354 before clearRunPhase runs; the refusal's way forward names lym batten cancel, which refuses again, and the new park-mark clear never runs for a parked run, against D6's rule that a cancel and the discard set Park aside"
    fix: "In internal/battencli/cancelcmd.go set cancelAside to runfsm.Aside{Cancel: true, Pause: true, Hold: true, ShedPause: true, PushOwed: true, Park: true} and add the park to its doc comment's list of what a cancel resolves itself. Add a row to TestCancelVerdict in internal/battencli/cancel_test.go over runfsm.Records{BattenFound: true, BattenStarted: true, ChildFound: true, Child: shedengine.Status{State: shedengine.StateRunning}, ParkedAt: 'Ahead-Await'} with empty inputs, wanting runfsm.AnswerAct and an empty reason; unverified that the row fails once Park is dropped from cancelAside, which it should, since Judge then derives Parked and Act waits."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-affected-set
    location: internal/tendercli/runintents.go:36
    summary: "lym tender resume of a parked run that a pause intent holds sets the pause aside, reads Parked and refuses with the parked way forward, so the pause cannot be lifted while the run is parked and the way forward's dobby resume never comes while the pause covers it; D6's list of verbs that set Park aside leaves tender resume out"
    fix: "The parent chooses one of two. Either accept the gap: a paused parked run is unpaused only after a goto or a cancel clears its mark, and the code stays as it is. Or add Park: true to resumeAside in internal/tendercli/runintents.go, with a row in the tender resume test over a parked, pause-intent run that wants the lift to go through, which widens D6's list of verbs that set the park aside."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/pairteardown/parkmark.go:251
    summary: "ClearParkMark settles a record holding an unsettled merged tip on every goto to Plan-Write, even when no park mark is held, though the Goal keys the clear and its settle on the mark; the settle-only case also has a broken retry, since a failed commit leaves the working file settled and the retried goto returns nil without committing"
    fix: "In ClearParkMark in internal/pairteardown/parkmark.go, read the committed mark with CommittedParkMark up front and return nil when neither the working record's Parked nor the committed mark is set. Only then write, setting Merged and Settled only when settle is true, the record holds a merged tip and it is not settled, and commit. A retry after a failed commit then still finds the committed mark and commits both the clear and the settle. Add a TestParkedGoto_OverRealHub row: a goto to Plan-Write of a running, unparked record holding a merged tip is refused as running and leaves the committed record unsettled."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/aheadawait_integration_test.go#TestParkedGoto_OverRealHub
    summary: "No row reaches the batten-run-lock half of parkedGotoAdmission, so removing the battenHeld check leaves every test green though the Goal names both locks"
    fix: "Add a row to TestParkedGoto_OverRealHub that parks the run at Ahead-Await and holds shedrun.RunLock(prime, slug) of the hub's prime for the test's length, as holdDriverLock does for the driver lock. Expect the refusal 'this run is running', the status still running and the committed mark kept. Unverified: whether awaitHub exposes the prime's location and the seed slug the admission uses (seedSlug of the task worktree's name); add a helper on awaitHub if not."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/battenshed/innerrun_respawncap_test.go#TestInnerRun_RespawnCapStopsWithoutProgress
    summary: "The once-per-process guard parkResumeSpent is unpinned: the resume-parked row runs one pass under the flag, so a reset on every Call, which would respawn without bound, still passes"
    fix: "Extend the AResumeParkedPassSpawnsAChildAlreadyAtTheCap subtest: after the resume pass, keep ResumeParked true and run respawnCap more passes with no status or progress write, then assert *h.spawns equals 2*respawnCap: the count restarts once and then stops at the cap again. Unverified that the harness's pass leaves no progress write, as the existing cap rows rely on."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/aheadawait_integration_test.go#TestParkedGoto_OverRealHub
    summary: "ClearParkMark's crash branch has no test: a working record with no mark beside a committed mark is committed, and removing that branch leaves every test green"
    fix: "Add a TestParkedGoto_OverRealHub row whose arrange parks the run at Ahead-Await, then rewrites the working record through loomshed.UpdatePlanAhead with Parked set to empty and does not commit. Expect the goto to succeed, the status paused at the target and the committed record's Parked empty."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/pairteardown/parkmark.go:253
    summary: "When the working plan-ahead record is absent while HEAD still holds a park mark, ClearParkMark returns nil and clears nothing, so the goto succeeds and the run reads Parked again once resumed"
    fix: "In ClearParkMark, when ReadPlanAhead reports the working record absent, read the committed record. If CommittedParkMark is non-empty, write the committed record back with Parked empty through loomshed.UpdatePlanAhead, applying the settle rule of F3, and commit it, as the found case does."
  - id: F8
    severity: LOW
    class: decision
    origin: lens:code-correctness
    location: internal/loomcli/gotoresume.go:411
    summary: "A working plan-ahead record that does not decode fails every goto after its move with the way forward 'run the same goto again', which can never succeed, and TestParkedGoto_OverRealHub asserts that text for exactly that case"
    fix: "The parent chooses one of two. Either accept that D6's 'the same goto again' stays the way forward even for an undecodable record. Or give the decode failure its own way forward, one that repairs the record through a lym verb, and change the corrupt-record row of TestParkedGoto_OverRealHub to assert it. No such verb was found in this review."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/aheadwiring.go:303
    summary: "parkedGotoAdmission probes the driver lock and batten's run lock and releases each at once, so a batten pass or its child start beginning between the probe and the written move is not excluded"
    fix: "Hold both probed locks until the goto's move is written: let the admission keep the locks it took and release them from the Admitted hook, or from a release func the admission returns that shedengine.Goto calls after the move. Keep the refusal unchanged when either lock is held."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/pairteardown/runread.go:325
    summary: "A running child whose committed plan-ahead record does not decode fails every ReadRun, so lym batten cancel, the very verb that would clear the record, refuses on its verdict probe and the dobby view drops the run every tick"
    fix: "In runReader.read, when the park-mark read fails with a decode error, read no park mark: log a warning naming the slug and the error, leave records.ParkedAt empty and go on. Keep failing on any other error. Add a TestReadRun row whose parkedHereErr wraps state.ErrDecode and that wants the records read with no ParkedAt. Unverified that loomshed.ParsePlanAhead wraps state.ErrDecode; if it does not, match on its own decode error."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedengine/doc.go:37
    summary: "The package doc still says Goto refuses a running run and names only Guard and Admitted as the recipe's hooks, while the diff adds GotoRequest.AdmitRunning"
    fix: "In internal/shedengine/doc.go's goto section, change 'Goto refuses a running run.' to say it refuses a running run unless the recipe's GotoRequest.AdmitRunning admits it, asked under the run lock, and add AdmitRunning to the hooks the recipe owner tells."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedverbs/doc.go:17
    summary: "The package doc lists Spec.GotoGuard and Spec.GotoAdmitted but not the new Spec.GotoAdmitRunning"
    fix: "Add a line after line 17 of internal/shedverbs/doc.go: Spec.GotoAdmitRunning admits a running run a goto may move, and nil admits none."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/pairteardown/doc.go:116
    summary: "The Run FSM inputs section does not say ReadRun reads a running child's park mark, at the pair's committed HEAD here or at origin's records branch tip otherwise, and the package doc does not mention the park-mark read and clear the package now holds"
    fix: "In internal/pairteardown/doc.go's '# Run FSM inputs' section, add that ReadRun reads a running child's park mark at the committed HEAD of the pair's records checkout when the pair stands here, otherwise at origin's records branch tip. Add a sentence to the package doc that the package also reads and clears a run's park mark."
  - id: F14
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/battencli/wire.go:1293
    summary: "The flag-to-seam wiring is unpinned at three sites: armAt passing c.actAside() to hubRunVerdict, InnerRunDeps.ResumeParked taken from c.resumeParked, and startCmd setting c.resumeParked once admitted; each test sets the field or calls the helper directly"
    fix: "Add a row to TestStart_RefusesResumeParkedForARunTheDobbyDoesNotDrive, or a sibling test in internal/loomcli/aheadawait_integration_test.go, whose dobby state names the run, wanting c.resumeParked true after RunE. Add an assertion in a battencli test that wires a receiver with resumeParked set and checks the InnerRun deps carry ResumeParked true. Unverified whether wire's InnerRun deps are reachable from a test without a full hub; if they are not, pin the armAt aside instead through c.runVerdict over a parked record."
  - id: F15
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/runfsm/state_test.go#TestDerive
    summary: "Parked's order above Landing, which D6 names, has no TestDerive row"
    fix: "Add a TestDerive row 'ParkedOverLanding': runfsm.Records{BattenFound: true, BattenStarted: true, ChildLanding: true, ParkedAt: 'Ahead-Await'} wanting runfsm.Parked."
---

### [BLOCKING] A cancel of a parked run is refused as parked

**Location:** `internal/battencli/cancelcmd.go:510`
**Issue:** `cancelAside` holds `Cancel`, `Pause`, `Hold`, `ShedPause` and `PushOwed`, but not `Park`.
`cancelVerdict` derives a parked run as `Parked`, `Act` waits under `parked`, and `cancel.go:354` returns `verdict.Refusal` before `clearRunPhase` runs.
The refusal's way forward is `ParkedWayForward`, which names `lym batten cancel <slug>` and so loops.
D6 names `lym batten cancel` and the discard among the verbs that set `Park` aside, and the cancel's new park-mark clear is unreachable for the one run it exists for.
The `TestCancelRun` rows inject a fake `Verdict`, so no test meets the real verdict.

### [MEDIUM] Tender resume cannot lift a pause on a parked run

**Location:** `internal/tendercli/runintents.go:36`
**Issue:** `resumeAside` sets the pause aside but not the park, and `tenderengine.Resume` refuses every wait but the terminal one.
A paused parked run is then refused with the parked way forward.
Its first branch, waiting for the dobby, cannot happen while the pause covers the run.
D6 does not list tender resume among the verbs that set the park aside, so the call is the parent's.

### [MEDIUM] A goto to Plan-Write settles a record that holds no park mark

**Location:** `internal/pairteardown/parkmark.go:251`
**Issue:** The early return is skipped whenever `settles(record)` holds, whatever `record.Parked` says.
`clearParkMarkAfterGoto` runs on every goto, so a goto to Plan-Write of an unparked run whose record holds an unsettled merged tip writes and commits merged and settled.
The Goal places that settle under the clear keyed on the mark.
The same path breaks its own retry: after a failed commit, the working file is already settled and the committed mark is empty, so the retried goto returns nil and leaves the committed record unsettled.

### [MEDIUM] The batten-run-lock admission has no test

**Location:** `internal/loomcli/aheadawait_integration_test.go#TestParkedGoto_OverRealHub`
**Issue:** The test reaches the no-mark refusal and the held-driver-lock refusal, but none of its rows holds batten's run lock in the prime, so dropping that probe passes every test.

### [MEDIUM] The once-per-process respawn reset is unpinned

**Location:** `internal/battenshed/innerrun_respawncap_test.go#TestInnerRun_RespawnCapStopsWithoutProgress`
**Issue:** The new subtest runs a single pass under `ResumeParked`.
A reset on every `Call` would pass it too, and would respawn a driverless child without bound for the whole resume pass.

### [MEDIUM] ClearParkMark's crash branch has no test

**Location:** `internal/loomcli/aheadawait_integration_test.go#TestParkedGoto_OverRealHub`
**Issue:** No row leaves the working record cleared beside a committed mark.
So the branch that commits a clear a crash left uncommitted, which D6's "the same goto repairs it" rests on, can be removed with every test green.

### [LOW] An absent working record with a committed mark is left parked

**Location:** `internal/pairteardown/parkmark.go:253`
**Issue:** The `!found` early return skips the committed-mark check the found case makes, so the goto succeeds while HEAD keeps the mark.

### [LOW] An undecodable working record's goto way forward cannot succeed

**Location:** `internal/loomcli/gotoresume.go:411`
**Issue:** `ReadPlanAhead` fails on every retry, so "run the same goto again" moves the run again and fails again.
D6 names that goto as the way forward, so whether a decode failure gets its own is the parent's call.

### [LOW] The goto admission's lock probes are not held through the move

**Location:** `internal/loomcli/aheadwiring.go:303`
**Issue:** `lockHeldAt` takes each lock and releases it at once.
The run lock `Goto` holds keeps a driver from stepping, but a batten pass and its child start may begin between the probe and the written move.

### [LOW] An undecodable committed plan-ahead record blocks the cancel

**Location:** `internal/pairteardown/runread.go:325`
**Issue:** The park read's error fails all of `ReadRun`.
The cancel then refuses on its verdict probe, and the dobby view drops the run each tick, though the cancel is what would clear the record.

### [LOW] shedengine's package doc still says goto refuses a running run

**Location:** `internal/shedengine/doc.go:37`
**Issue:** The goto section reads "Goto refuses a running run." and names only `Guard` and `Admitted` as the recipe's hooks, which `AdmitRunning` now contradicts.

### [LOW] shedverbs' package doc omits GotoAdmitRunning

**Location:** `internal/shedverbs/doc.go:17`
**Issue:** Lines 17 and 18 list `Spec.GotoGuard` and `Spec.GotoAdmitted` only.

### [LOW] pairteardown's package doc omits the park-mark read and clear

**Location:** `internal/pairteardown/doc.go:116`
**Issue:** The "Run FSM inputs" section and the package doc say nothing of the park read `ReadRun` now makes, or of `CommittedParkMark` and `ClearParkMark`.

### [LOW] The resume-parked flag's wiring is unpinned

**Location:** `internal/battencli/wire.go:1293`
**Issue:** `armAt`'s `c.actAside()`, `InnerRunDeps.ResumeParked: c.resumeParked` and `startCmd`'s `c.resumeParked = true` can each be dropped with every test green.
The tests call `actAside`, set `resumeParked` on a bare receiver, or set `ResumeParked` on the harness directly.

### [LOW] Parked above Landing has no TestDerive row

**Location:** `internal/runfsm/state_test.go#TestDerive`
**Issue:** The new rows pin Parked against Running, Halted, Paused and Cancelling, but not against Landing, which D6 also names.

## Rejected

- code-tests: a failed park-mark read from origin has no `TestReadRun` row. `runReader.read` sends both seams through one `parked` variable and one error wrap (`runread.go:321-327`), and the `AParkMarkReadErrorNamesTheReadAndTheSlug` row already reaches that wrap.
- code-tests: the missing cancel test over a parked verdict. It is the same defect as F1, whose fix adds the `TestCancelVerdict` row.
- code-correctness F2 (the settle-only retry that does not commit). Folded into F3, whose fix removes the settle-only path that causes it.
