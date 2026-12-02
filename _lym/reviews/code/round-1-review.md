---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/run.go#Runner.Send
    summary: The gate hold is check-then-act, so a line whose Send read no hold can still be typed after the gate entry has started.
    fix: "Move the gate-hold check into the verified send path so it runs right before the paste, not only at the top of Runner.Send. sendContext already carries runDir (internal/shuttleengine/send.go, sendContext.runDir). In sendVerified, after the idle wait and before anything is cleared or pasted, return the same *SessionBusyError Runner.Send returns today when gateHolds(sc.runDir) holds. Keep the early check in Runner.Send. The run's own re-prompt and pending sends go out after endGateHold, so the moved check does not hold them. Unverified: that no gate closure sends to the writer through the verified path while its own hold stands; grep the Gate closures that call newSendContext before moving the check."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/circling.go#circlingWayArbiterHolds
    summary: The refusal and the orch role say to wait for the driver's hand-back, but role-autonomy.md sends the orch to settle an arbiter attempt left with no driver, where no hand-back comes and only the marker's deadline frees the stop.
    fix: "Reword circlingWayArbiterHolds so the deadline alone frees the stop, for example: way forward: wait for the arbiter's verdict, or for the deadline named here to pass; the verbs admit you once the run's driver hands the stop on or that deadline has passed, with or without a hand-on. In contracts/orchrole/orch-role.md, change the added line to: While the run's arbiter still holds a stop, the circling verbs refuse you and name its attempt and deadline; settle the stop once its hand-on reaches you or that deadline has passed. In contracts/orchrole/role-autonomy.md, add to the bullet on an arbiter attempt left with no driver and no live arbiter that the circling verbs refuse until the deadline their refusal names."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/circling.go#settlerRefusal
    summary: No test reaches the deadline comparison that ends the arbiter hold, so dropping or inverting it would lock the parent out of a stop a crashed arbiter left a marker on.
    fix: "Move the deadline decision where TestCirclingVerb_Refusals reaches it. Make arbiterHold return the marker and whether it was found, and have settlerRefusal compute held as found && now.Before(marker.Deadline), taking now from a new circlingDeps field `now func() time.Time` that preRun sets to time.Now. In circlingFake, return a marker whose Deadline is 2026-11-30T10:00:00Z and set now to a fixed time before or after it, replacing the arbiterHeld bool. Add one row to TestCirclingVerb_Records: a non-arbiter caller with a marker found but past its deadline records its decision. Unverified: that the existing rows still fail when the comparison is broken once they are rewritten onto the clock."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/gate_test.go#TestGate_HoldsWriterInputWhileEntryRuns
    summary: No test pins that a gate hold naming a dead process holds nothing, so a crashed gate could keep the writer's mail queued without a test failing.
    fix: "In TestGate_HoldsWriterInputWhileEntryRuns, before evaluateGate, write the gate hold file in runDir naming a pid no process holds, and assert that fx.Runner.SessionIdle(\"strand-1\") does not return Reason gateHoldReason and that Send does not fail with the gate-hold busy error. Unverified: whether the fixture's fakeReed lets SessionIdle reach a reading past the hold check; if it does not, assert only that gateHolds(runDir) is false through an export_test.go wrapper. Do not swap the package-level isAlive seam, since the test runs in parallel."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/circling.go#circlingState.preRun
    summary: A geometry read error inside runArbiterStrand reads as not-the-arbiter, so the arbiter's own call is refused with a message telling it the arbiter holds the stop.
    fix: "In circlingState.preRun, when strand is non-empty, read hubgeom.ReedGeometry(target) once; if it fails, set an arbiterCallerErr on circlingDeps, and make settlerRefusal return \"read the run's reed geometry to tell whether the caller is the run's arbiter: <err>; \" + circlingWayRetry before any other check when it is set. Leave runArbiterStrand's false-on-error behaviour for decision add unchanged."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger blast radius names shuttle, but the diff also changes what lym loom circling accept and continue admit at every Bouncer stop, so a defect there breaks loom's review settling too."
    fix: "In the ## Merge danger section, replace the line `**Blast radius:** shuttle` with `**Blast radius:** runs`."
---

### [MEDIUM] Gate hold can be bypassed by a send already past its check

**Location:** internal/shuttleengine/run.go#Runner.Send
**Issue:** `Runner.Send` reads `gateHolds(runDir)` once, before `sendVerified`'s idle wait and paste (`run.go:1515`).
`evaluateGate` writes the hold after the boundary's idle check (`wait.go:1931`) and does not re-read the writer's state.
A creel delivery that read no hold can therefore type its line after the closure, and with it the gate fixer, has started.
That is the overlap `gate-fixer-overlaps-writer` asks to stop, narrowed to the length of one send's idle wait rather than removed.

### [MEDIUM] The arbiter-hold refusal assumes a live driver

**Location:** internal/loomcli/circling.go#circlingWayArbiterHolds
**Issue:** `contracts/orchrole/role-autonomy.md:71-77` tells the orch to settle with a circling verb an arbiter attempt left with no driver and no live arbiter.
`finish` in `internal/shedarbiter/call.go` never ran there, so the marker stands, and `settlerRefusal` refuses the orch until its deadline.
The refusal's way forward and the new `orch-role.md` line both tell the orch to wait for a hand-back from the driver, which does not exist in that case.

### [LOW] Arbiter-hold deadline expiry is untested

**Location:** internal/loomcli/circling.go#settlerRefusal
**Issue:** The comparison `time.Now().Before(marker.Deadline)` lives in `preRun`'s closure, and `circlingFake` returns `held` directly (`circling_test.go:163-165`).
The summary names this release as the guard against a crashed arbiter locking the parent out, and nothing would fail if it broke.

### [LOW] Stale gate-hold release is untested

**Location:** internal/shuttleengine/gate_test.go#TestGate_HoldsWriterInputWhileEntryRuns
**Issue:** The test covers a live hold its own entry removes.
The `isAlive` branch of `gateHolds` (`gatehold.go:115-122`), which keeps a crashed gate from holding the writer's mail for good, is reached by no test.

### [LOW] Geometry error misreports the arbiter to itself

**Location:** internal/loomcli/circling.go#circlingState.preRun
**Issue:** `runArbiterStrand` (`decision.go`) answers false when `hubgeom.ReedGeometry` fails.
In `circling`, the arbiter then meets "the run's arbiter holds the stop … wait for the arbiter's verdict", which is false about the caller, and per its stencil it hands on a stop it holds.

### [LOW] Blast radius names less than the diff can break

**Location:** _lym/landing/summary.md
**Issue:** The diff changes shuttle's input delivery and also the admission rule of both circling verbs at every Bouncer row, plus the orch role's settling instructions.
`shuttle` covers only the first.

## Rejected

- correctness F2 (marker written only after the arbiter strand starts): the window is the spawn's few seconds, sits outside the diff in `shedarbiter/call.go`, and `record`'s `ErrCirclingDecided` still refuses a second decision; moving the write before the spawn needs a strand GUID the marker's other readers rely on.
- correctness F4 (any arbiter strand of the run passes, not only the marker's attempt): an attempt is concluded, and its strand stopped through `concludeWait`, before a later attempt spawns, so a live earlier-attempt arbiter is not a state the driver produces.
- correctness F5 (pid reuse keeps a stale gate hold): the same liveness rule the package's wait marker uses, and `Wait` removes the file on its next entry; a reused pid on a crashed driver's hold is too remote for a finding.
- tests lens MEDIUM severity on the deadline-expiry gap: kept as F3 at LOW, since a run stalled at a stop until an operator acts is neither wrong code landed, data lost nor a corrupted record.
