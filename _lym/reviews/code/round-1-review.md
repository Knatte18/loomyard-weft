---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/pauserecord/record.go#CoveredError
    summary: CoveredError and heldLine test HoldReason before BoltHoldCaller, so a bolt-hold entry carrying a hold reason names `lym tender resume <slug>` as its way forward while the adopt hold stands, a step Resume refuses
    fix: "In internal/pauserecord/record.go CoveredError, move the `e.Caller == BoltHoldCaller` branch above the `e.HoldReason != \"\"` branch, and in that bolt-hold branch append the reason when one is set (e.g. \"...holds this run since %s (held for: %s); way forward: wait for that adopt's hold to clear...\"), keeping its existing way forward. Make the same reorder in internal/pauserecord/hold.go heldLine. Leave the hold branch for entries whose Caller is not BoltHoldCaller as it is. Update both doc comments to say a bolt-hold entry reads as an adopt's hold even when it carries a hold reason."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-tests
    location: internal/pauserecord/record_test.go#TestCoveredError
    summary: The new hold refusal of CoveredError, reachable through loomcli's verbs (driverresume.go, pausehold.go), lands with no test that reaches it and asserts its message, as PATTERN-refusal-way-forward requires; heldLine's hold line is untested too
    fix: "Add rows to the table of TestCoveredError (record_test.go:414, package pauserecord), each asserting the exact message: a slug entry with HoldReason \"waits on review\" and Caller EXTERNAL, whose want names the reason and `lym tender resume <slug>` then the retry; and a BoltHoldCaller entry carrying a HoldReason, whose want is the adopt's-hold refusal F1 produces. Add the matching assertion for heldLine's hold line in a test of package pauserecord; unverified: whether TestWaitUncovered (hold_test.go:48) captures the line it writes, so a direct table test of heldLine may be needed instead."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/pauselift.go#nextPauseEpisode
    summary: The held mark comes only from what the dobby sees at its ticks, so a hold set and lifted by `lym tender resume <slug>` between two ticks, or while the dobby is down, is never marked and the lift resumes a run the orch held
    fix: "In internal/pauserecord/record.go add Coverage.HoldLiftedAt time.Time, set in CoverageOf to the latest ResumedAt among r.Resumed entries that cover the slug and carry a HoldReason (resumed entries are kept for Retention, 7 days). In internal/battencli/dobbyreads.go DobbyRuns set a new RunView.HoldLiftedAt from it. In internal/dobbyengine/pauselift.go give PauseEpisode a `Since time.Time` json field, set when an episode starts (the default and sameStop arms) to run.PausedSince. In nextPauseEpisode, in both the covered and the uncovered branch, set episode.Held when run.HoldLiftedAt is not before episode.Since, before deciding whether to drop a lifted episode. Add a TestDrivePasses_PauseLiftLeavesAlone row where the hold appears only in HoldLiftedAt."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/dobbyengine/pauselift.go#nextPauseEpisode
    summary: Any stop made while covered counts as the pause's hand-back, including an awaiting hand-off or a block or failure the pause did not cause, which the lift then resumes silently through batten's checkRunStatus; D4 limits the resume to the hand-back for that pause
    fix: "The parent chooses between two options. (a) Accept that every stop made while covered is the hand-back, and record that reading. (b) Narrow the hand-back: in nextPauseEpisode exclude stops whose State is awaiting (shedengine.StateAwaiting), and count a failed or blocked stop only when batten raised it as a pause refusal, through a named kind on the status, never by matching message text; this needs the status to carry such a kind, which it does not today (unverified beyond battencli/arm.go coveredRefusal)."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:56
    summary: The orch role text still says dobby does not resume a halted or paused batten run, so the orch may hand-pass a run the dobby is already resuming after a pause lift
    fix: "In contracts/orchrole/orch-role.md item 2 (line 56), add a second exception after the reached-parent one: a run that stopped while a `lym tender pause` entry covered it is resumed by dobby once no entry covers it, unless a hold set with `lym tender pause <slug> --hold <reason>` covered it; such a held run waits for you."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/battencli/dobbyruns_integration_test.go#TestDobbyRuns_ReadsTheKeptCancelTheHandOverMarkTheOwnerAndTheBoltHold
    summary: No test pins that DobbyRuns fills PausedSince, PauseHold and StoppedAt, nor newestEntryAt's LastAt-over-At choice and its zero on a parse failure; every dobby test sets these by hand
    fix: "Extend TestDobbyRuns_ReadsTheKeptCancelTheHandOverMarkTheOwnerAndTheBoltHold (dobbyruns_integration_test.go:26) with a live slug entry carrying a HoldReason and a known PausedAt, and a batten status whose newest history entry has both At and LastAt; assert the view's PausedSince equals that PausedAt, PauseHold is true and StoppedAt equals LastAt parsed. Add a row whose LastAt is empty to assert At is used, and one whose time does not parse to assert zero. Unverified: the test's fixture helpers for writing the pause record and history."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/pauselift_test.go#TestDrivePasses_PauseLiftResumesTheHandBack
    summary: "The D4 criterion clause that a lift resume of a run whose driver has not parked does not block the tick and resumes on a later tick is pinned only by a fake pass held in flight that exits 0; the real path, where batten's inner run retries ErrChildNotParked while batten reads running at Run-Shed, has no row"
    fix: "Add a row or step to TestDrivePasses_PauseLiftResumesTheHandBack where the lift's pass exits 0 and leaves the run running at Run-Shed (batten resumed, its child not yet started because the driver had not parked); assert the episode is dropped and that the next probe tick gives a pass through planPass. Leave the no-wait flag itself to the existing childStartArgs coverage, and name that test in the row's comment."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:77
    summary: The Merge danger blast radius `dobby` names less than the diff can break; the diff also changes what `lym tender resume` with no slug lifts, the pause record every reader decodes, and the refusals loom and shuttle render from CoveredError
    fix: "In _lym/landing/summary.md, change the `**Blast radius:**` line to `**Blast radius:** hub`."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/tenderengine/bolthold.go#boltHoldRefusal
    summary: Several texts still say the dobby lifts every bolt-hold entry once the adopt's hold clears, which is now false for one carrying a hold reason, and the overview omits `--hold`
    fix: "Add, to each of these, that a bolt-hold entry carrying a hold reason instead becomes a hold that only `lym tender resume <slug>` lifts: boltHoldRefusal in internal/tenderengine/bolthold.go:171-173; the resume help in internal/tendercli/cli.go:262-264; the BoltHoldCaller doc comment in internal/pauserecord/record.go:23; internal/pauserecord/doc.go:14; the RunView.Held comment in internal/dobbyengine/passes.go:73. In docs/overview.md:887 change the verb to `lym tender pause [<slug>] [--grace <seconds>] [--hold <reason>]`."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/tenderengine/bolthold.go#SyncBoltHold
    summary: When the adopt hold moves machines, a bolt-hold entry carrying a hold reason is lifted and then re-paused; a failed Pause loses the orch's hold, and the lift has already sent its sessions resume lines
    fix: "In SyncBoltHold's machine-move path (bolthold.go:95-105), when own.HoldReason is set, rewrite the entry in place under one pauserecord.Update instead: match it as keepAsHold does (sameEntry and BoltHoldCaller) and set its Machine to req.Machine, keeping PausedAt, Sessions and HoldReason; add the slug to report.Written. Keep Lift then Pause for entries with no hold reason. Add a TestSyncBoltHold assertion that the moved entry keeps its sessions."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/pauselift_test.go#TestDrivePasses_PauseLiftLeavesAlone
    summary: "Nothing pins liftResumable's refusals for ReachedParent, CancelMarker, DriverLockHeld and a non-paused wait verdict, nor nextPauseEpisode dropping a done run's episode; the summary claims the reached-parent case"
    fix: "Add TestDrivePasses_PauseLiftLeavesAlone rows that fail the run while covered, lift, and then set one of: ReachedParent true on a shed-paused run, CancelMarker true, DriverLockHeld true, Verdict waitVerdict(runfsm.ReasonHeld). Add a row that sets State to runStateDone after the hand-back and asserts h.state().Pause is nil."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/tendercli/cli.go#pauseCmd
    summary: No test pins that `lym tender pause <slug> --hold <reason>` reaches PauseRequest.HoldReason, the option the Exports line fixes for consumers
    fix: "Add a tendercli test that runs `pause <slug> --hold <reason>` against a test hub and asserts the live entry's hold_reason. Unverified: the existing tendercli cli_test.go harness for running pauseCmd; use the one it has."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/pauselift.go#stoppedWhileCovered
    summary: History times are written to the second (shedengine nowRFC3339) while PausedAt keeps sub-seconds, so a run first seen already stopped in the second its pause began reads as stopped before it and is never resumed
    fix: "In stoppedWhileCovered compare against run.PausedSince.Truncate(time.Second), and update its doc comment to say the comparison is to the second, so a stop in the pause's own second counts as made while covered."
  - id: F14
    severity: LOW
    class: decision
    origin: lens:code-correctness
    location: internal/dobbyengine/pauselift.go#nextPauseEpisode
    summary: A stop that leaves no history entry, such as launch never ready or agent died, made before the dobby's first tick under the pause, is never resumed, since StoppedAt is the older entry's time
    fix: "The parent chooses between two options. (a) Accept the gap, as the change description already states. (b) Fall back to batten's status file modification time (RunView.StatusModified) when it is later than StoppedAt. This risks counting a stop made before the pause whose status file a later write touched; unverified which writes touch the status of a stopped run."
  - id: F15
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/tenderengine/bolthold.go#keepAsHold
    summary: keepAsHold returns nil when the entry is no longer live or no longer a bolt-hold entry, so report.Holds lists a slug whose entry it never changed
    fix: "Make keepAsHold return (changed bool, err error), true only when it rewrote an entry, and append the slug to report.Holds in SyncBoltHold only when changed is true."
---

### [BLOCKING] A bolt-hold entry carrying a hold reason names a refused resume as its way forward

**Location:** `internal/pauserecord/record.go:314` (`CoveredError`) and `internal/pauserecord/hold.go:540` (`heldLine`)

**Issue:** Both branches now check `HoldReason` before `BoltHoldCaller`.
A hold set over an adopt's bolt-hold entry (`pause.go:157`) therefore refuses with `run "lym tender resume <slug>"`.
While the adopt hold stands, `Resume` refuses that very call with `boltHoldRefusal` (`resume.go:144-151`).
So the way forward is unreachable.

### [BLOCKING] The new hold refusal has no test that reaches it

**Location:** `internal/pauserecord/record_test.go:414` (`TestCoveredError`)

**Issue:** `CoveredError` is rendered by loomcli's `driverresume.go` and `pausehold.go`, so it is a refusal of a bound module under PATTERN-refusal-way-forward.
That pattern requires a new refusal to land with a test that reaches it and asserts its message.
No row of `TestCoveredError` carries a `HoldReason`, and `heldLine`'s hold line is not asserted anywhere.

### [MEDIUM] A hold the dobby never sees on a tick does not keep the run held

**Location:** `internal/dobbyengine/pauselift.go:234`

**Issue:** `episode.Held` is set only from `run.PauseHold` on a tick that sees the hold.
Suppose the orch sets a hold and lifts it with `lym tender resume <slug>` between two ticks, or while the dobby is down.
The episode then stays unheld, and the lift resumes the run.
D4 says such a run waits for the orch or the operator, and its Bound says the lift never resumes a run the orch holds.
The pause record keeps the resumed hold entry for `Retention`, so the hold can be read even after it has lifted.

### [MEDIUM] Every stop made while covered is treated as the pause's hand-back

**Location:** `internal/dobbyengine/pauselift.go:228-233`

**Issue:** A stop the pause did not cause is resumed silently at the lift, because `checkRunStatus` resumes those states (`arm.go:540`).
Such stops include an awaiting hand-off, a block, or a failure of the step that was in flight when the pause began.
D4 asks for "the hand-back for that pause".
The change description reads that as any stop while covered, and the record does not settle which reading holds, so the parent must rule.

### [MEDIUM] The orch role text says the dobby never resumes a halted or paused run

**Location:** `contracts/orchrole/orch-role.md:56`

**Issue:** The text names only the reached-parent exception.
After this diff the dobby also resumes a run handed back for a pause, so the orch may hand-pass a run the dobby is already resuming.

### [MEDIUM] The listing fields that decide an unseen hand-back are untested

**Location:** `internal/battencli/dobbyreads.go:244-246,347-363`

**Issue:** `PausedSince`, `PauseHold`, `StoppedAt` and `newestEntryAt` are set by hand in every dobby test and asserted by no `DobbyRuns` test.

### [MEDIUM] The not-parked clause of the D4 criterion is not driven on its real path

**Location:** `internal/dobbyengine/pauselift_test.go:385-408`

**Issue:** Batten's inner run retries `ErrChildNotParked` itself (`battenshed/innerrun.go:1049`), so a lift pass leaves batten running at Run-Shed.
The test instead keeps the run at its hand-back after the pass exits, a state the real path does not produce.
No row shows the episode dropping and normal driving taking over.

### [MEDIUM] The blast radius names only the dobby

**Location:** `_lym/landing/summary.md:77`

**Issue:** The diff also changes what `lym tender resume` with no slug lifts.
It changes the pause record format every pause reader decodes, and the refusal and held-line texts loom and shuttle render.
`dobby` names less than that.

### [LOW] Texts still say the dobby lifts every bolt-hold entry

**Location:** `internal/tenderengine/bolthold.go:171-173`, and the others listed in the fix

**Issue:** An entry carrying a hold reason now becomes a hold that only a slug resume lifts, so these texts are wrong for it, and the overview lacks `--hold`.

### [LOW] A machine move can lose the orch's hold

**Location:** `internal/tenderengine/bolthold.go:95-105`

**Issue:** The move lifts the entry and then pauses again.
Between the two steps the sessions get resume lines, and a failed `Pause` leaves no entry and no reason.
That contradicts the function's own doc, which says a failure leaves the slug's entries as they are.

### [LOW] Lift refusals and the done-run drop have no rows

**Location:** `internal/dobbyengine/pauselift.go:246-256`, `:201-203`

**Issue:** No row pins these four branches, and the change description claims the reached-parent case:
- `ReachedParent`;
- `CancelMarker`;
- `DriverLockHeld`;
- a non-paused wait.

### [LOW] The `--hold` flag's wiring is untested

**Location:** `internal/tendercli/cli.go:657,665`

**Issue:** No test pins that the flag reaches `PauseRequest.HoldReason`.

### [LOW] A stop in the pause's own second is missed

**Location:** `internal/dobbyengine/pauselift.go:190`

**Issue:** History times have one-second precision (`shedengine/run.go:648`), while `PausedAt` keeps sub-seconds.

### [LOW] An entry-less stop before the first tick is never resumed

**Location:** `internal/dobbyengine/pauselift.go:224-226`

**Issue:** The change description calls this deliberate, but it drops a D4 hand-back for the commonest entry-less stops, so the parent must choose.

### [NIT] `report.Holds` can list an unchanged slug

**Location:** `internal/tenderengine/bolthold.go:110-115,134-145`

**Issue:** `keepAsHold` reports success even when it matched no entry.

## Rejected

- Scope: the code-scope lens traced every change to a goal point or to an edit a traced change forces, and found every goal point built; nothing to reject or add.
- `contracts/orchrole/role-beams.md:155-156`, which says a no-slug resume lifts the orch's own slug hold: it stays true while the orch pauses without `--hold`, and moving the orch onto `--hold` is the consuming task's work.
