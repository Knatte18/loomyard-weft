---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/dobbyengine/config.go:139
    summary: beam.hub_max_runs is classified CategoryNone, but PATTERN-config-layers' Machine category covers a bound on a resource every worktree of the hub on that machine shares
    fix: "In internal/dobbyengine/config.go ConfigSpec, classify HubMaxRunsKey as configengine.CategoryMachine, as gateslot classifies gate.slots (internal/gateslot/config.go:172). That opens the key to `<BoltDir>/.lym/config/beam.machine.yaml` and closes it to the local layer. Run TestLoadConfig, TestHubSlots and TestBeamModes and adjust any row that set the key in a local layer. In _lym/landing/summary.md, keep the claim that the cap resolves over hub, machine and prime layers only once the classification makes it true; today beam has no Machine key, so no machine layer stacks for beam."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/battencli/dobbyreads.go#HubSlots
    summary: HubSlots counts another dobby's run whose batten state is done, a run that dobby's own count drops, so a done run under a re-released entry fills a hub slot nobody uses
    fix: "In battencli.HubSlots, skip a run whose run.status.State is shedengine.StateDone unless its driver lock is held, using the package's lockHeld(shedrun.DriverLock(prime, run.slug)), the rule BuildView applies (internal/dobbyengine/view.go:118) for a reader outside the dobby's process. Add a TestHubSlots row with a status of state done and no held lock, wanting OtherRuns 0. The claim 'under the same slot rule' in internal/dobbyengine/doc.go and the change description then holds."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/doc.go:83
    summary: "The stated overshoot bound, 'the cap holds to within one start each', is false: a dobby starts several tasks per tick from one hub read, and another dobby's first pass is invisible to HubSlots until its status file exists"
    fix: "Replace the bound in internal/dobbyengine/doc.go (the bullet that says 'so the cap holds to within one start each') and in _lym/landing/summary.md under Design decisions ('at most one start per dobby') with the bound the code gives: each dobby may start up to the slots its own hub read leaves free, so dobbies whose first passes have not yet left a status file can together pass the cap by up to the free slots each of them saw. Example: two idle dobbies with beam.hub_max_runs 8 and beam.max_runs 8 that tick together can start 16."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger door says two-way, but the diff adds a beam.yaml key an older binary refuses: once a hub file sets hub_max_runs, a binary without this change refuses every beam.yaml load on that hub, so the blast radius 'dobby' also names less than the diff can break"
    fix: "In _lym/landing/summary.md under ## Merge danger, set the door line to `**Door:** one-way` and the blast radius line to `**Blast radius:** hub`. PATTERN-config-layers' 'Keys the template lacks' states the refusal: a load refuses a key the running template lacks until a reconcile or --unset removes it."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/starts_test.go#TestStartReady_HubMaxRuns
    summary: The lazy once-per-tick hub read, a failed HubSlots read and the starts-resume log line have no test row
    fix: "In TestStartReady_HubMaxRuns, count calls to the HubSlots stand-in and add rows: a tick with no ready task wants 0 calls; a tick that starts two tasks wants 1 call; a stand-in returning an error wants the tick's error and no start. Add a row that ticks once with a full hub, then frees it (a second h.tick with a HubSlots returning room) and wants the line 'starts resume: 2 runs in flight across the hub, under beam.hub_max_runs 4' for its own literal values."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/battencli/hubslots_integration_test.go#TestHubSlots
    summary: "Behaviour the diff adds with no row: HubSlots leaving out a pawl run without its landing hold, WaitingTask.Ready() false under AtHubMaxRuns, readHubSettings marking the hub cap unread, and a write to beam.hub_max_runs refreshing the board files"
    fix: "Add a TestHubSlots row whose subject entry is a beam project (kind project, beam true) in a run status without its landing hold, wanting OtherRuns 0. In internal/dobbyengine/view_test.go, assert Ready() is false for the waiting task the new TheHubCapHoldsBack row marks AtHubMaxRuns. In TestBeamModes_AFailedReadCostsItsOwnValue, break the hub layer's beam.yaml for hub_max_runs only if that keeps the other cells' expectations, else add a row that does and wants MaxRuns unread. Add a row writing hub_max_runs to the table in internal/configcli/boardrefresh_integration_test.go."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battencli/dobbyreads.go#DobbyViewReader.Read
    summary: A failed hub read, such as an invalid prime beam.yaml, turns every dobby's view into unreadable although View.HubMaxRuns has a nil form for a view that read no hub cap
    fix: "In DobbyViewReader.Read, on a HubSlots error log one logger.Warn naming the error and build the view with Hub nil instead of returning the error. Update the method's doc to say the view omits the hub cap when it does not read."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/starts.go#startReady
    summary: "A HubSlots read error returns from startReady, so tick returns before countLandings and clearDoneRuns (loop.go:762-770); a broken prime beam.yaml, now read by every beam's dobby, stops landing counts and done-run clearing in every beam while a task is ready"
    fix: "In startReady, on a HubSlots error hold the tick's starts and return nil, logging the failure once per episode through a failure-episode field on daemon like readyRead in holdReadyBeam, and recover it on the next successful read. Document the hold in startReady's doc and in the start bullets of internal/dobbyengine/doc.go."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battencli/dobbyreads.go#HubSlots
    summary: An owners.Effective failure on one run fails the whole hub count, stopping starts in every dobby, while HubSlots' doc leaves a run out with one Warn when its seed, parent or status does not read
    fix: "In HubSlots, when owners.Effective returns an error, log one logger.Warn naming the slug and the error and leave the run out, as battenRunsWhere does for an unreadable parent. Add 'or owner' to the doc line listing what leaves a run out."
  - id: F10
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/boardengine/beammodes.go#hubSettingsLine
    summary: The board entry asks the README's Settings table to show the hub cap beside each beam's; the diff puts it on the hub line under the table, a placement no added entry licenses
    fix: "Two choices for the parent: accept the hub-line placement the change description argues for, or add a hub max runs cell beside the max runs cell of each table row in boardengine's settingCells. The fixer leaves the code in place and defers this finding to the run's parent."
  - id: F11
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/dobbyengine/starts.go#startReady
    summary: An open front task starts past beam.hub_max_runs; the board entry asks every dobby to check the hub cap before a start and grants no front-task exemption
    fix: "Two choices for the parent: accept the exemption, which extends the existing beam.max_runs one, or drop the !pastMaxRuns condition on the hub check in startReady and the matching isFront skip in BuildView, and change the AnOpenFrontTaskStartsPastAFullHub row to want no start. The fixer leaves the code in place and defers this finding to the run's parent."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/battencli/cli.go:59
    summary: The package doc lists the dobby header as carrying beam.max_runs and the waits-on reasons ending in beam.max_runs; the diff adds beam.hub_max_runs to both and leaves this list out of date
    fix: "In internal/battencli/cli.go, change line 59 to 'with its `beam.max_runs` and `beam.hub_max_runs`' and the reason list at line 69 to end '; `beam.max_runs`; and `beam.hub_max_runs`'."
  - id: F13
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/view.go:12
    summary: The View doc still reads 'whether it is alive and its beam.max_runs' while the type now carries beam.hub_max_runs
    fix: "Change the View doc comment to 'View is one reading of a dobby: whether it is alive, its beam.max_runs and, when read, beam.hub_max_runs.'"
  - id: F14
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:503
    summary: "'max runs across every beam' leaves out that the cap counts the prime's runs too and holds per machine"
    fix: "In docs/overview.md, change 'max runs across every beam' to 'max runs across the prime and every beam on that machine'."
---

### [BLOCKING] beam.hub_max_runs takes the wrong config category

**Location:** internal/dobbyengine/config.go:139
**Issue:** PATTERN-config-layers' Machine category reads "a bound on a resource every worktree of the hub on that machine shares".
The new key is exactly that: its own doc, the template comment and the change description all say it caps runs on this machine, protecting the machine's gate slots, which `gate.slots` already classifies `CategoryMachine`.
Classified `CategoryNone`, it stays open to the local layer and gets no machine layer, since beam has no Machine key.
The change description's "(hub, machine and prime layers)" is therefore false today.

### [MEDIUM] HubSlots counts done runs that their own dobby frees

**Location:** internal/battencli/dobbyreads.go#HubSlots
**Issue:** `drivePasses` drops a run in state done unless a pass is in flight (`internal/dobbyengine/passes.go:218-221`), and `BuildView` drops it unless its driver lock is held (`view.go:118`).
`HubSlots` filters only on `entryEnded` and `runTakesNoSlot`, so a done run under a released entry, the case `DobbyTasks` handles at `dobbyreads.go:568`, fills a slot in every other dobby's count.
The doc's "under the same slot rule" does not hold.

### [MEDIUM] The stated overshoot bound is false

**Location:** internal/dobbyengine/doc.go:83
**Issue:** A dobby reads `HubSlots` once per tick and starts every ready task up to the slots that read left free.
Another dobby's first pass stays invisible to `HubSlots` until its status file exists (`dobbyreads.go:115`).
Two idle dobbies at `beam.hub_max_runs: 8` and `beam.max_runs: 8` ticking together can each start 8, so the cap does not "hold to within one start each".
The change description repeats the claim.

### [MEDIUM] Merge danger calls a two-way door on a key older binaries refuse

**Location:** _lym/landing/summary.md
**Issue:** The diff adds a `beam.yaml` key.
Once an operator writes `hub_max_runs` into the hub file, a binary without this change, on another machine of the hub or after a revert, refuses every `beam.yaml` load there until a reconcile or `--unset` removes the key.
The new default of 8 also changes how many runs an existing hub drives across beams.
That reaches every dobby, `lym beam status` and the board files, so `dobby` names less than the diff can break.

### [MEDIUM] Lazy hub read, failed read and resume line have no row

**Location:** internal/dobbyengine/starts_test.go#TestStartReady_HubMaxRuns
**Issue:** Removing the `hub == nil` guard, reading the seam before a start is due, swallowing its error or dropping the resume line passes every row.
The package doc and `startReady`'s doc state each of these behaviours.

### [LOW] Further behaviour with no row

**Location:** internal/battencli/hubslots_integration_test.go#TestHubSlots
**Issue:** No row covers `HubSlots` leaving out a pawl run without its hold, `Ready()` under `AtHubMaxRuns`, the unread hub cap in `readHubSettings`, or the board refresh on a write to the key.

### [LOW] A failed hub read blanks the whole dobby view

**Location:** internal/battencli/dobbyreads.go#DobbyViewReader.Read
**Issue:** `View.HubMaxRuns` and `ViewInput.Hub` have a nil form, yet the reader returns an error, so one invalid prime `beam.yaml` shows every beam's dobby as unreadable in `lym beam status`.

### [LOW] A failed hub read skips the rest of the tick

**Location:** internal/dobbyengine/starts.go#startReady
**Issue:** `tick` returns on a `startReady` error before `countLandings` and `clearDoneRuns` (`loop.go:762-770`).
A broken prime `beam.yaml` was never read by a beam's dobby before; now it stops those steps in every beam while a task is ready.

### [LOW] One unresolved owner fails the whole hub count

**Location:** internal/battencli/dobbyreads.go#HubSlots
**Issue:** `owners.Effective` recurses through `parents.Of` to the parent beam; an error there returns from `HubSlots`, stopping every dobby's starts, while the doc's rule for a run that does not read is to leave it out with one Warn.

### [LOW] The hub cap sits under the Settings table, not beside each beam's

**Location:** internal/boardengine/beammodes.go#hubSettingsLine
**Issue:** The board entry's second idea asks the Settings table to show the hub cap beside each beam's.
The change description argues for the hub line; no added entry records that call, so it is the parent's to rule.

### [LOW] An open front task starts past the hub cap

**Location:** internal/dobbyengine/starts.go#startReady
**Issue:** The board entry asks every dobby to check the hub cap before a start.
The diff extends the front task's `beam.max_runs` exemption to the hub cap; no added entry records that call, so it is the parent's to rule.

### [LOW] battencli package doc lists only beam.max_runs

**Location:** internal/battencli/cli.go:59
**Issue:** The header and the waits-on reason list the doc gives now omit `beam.hub_max_runs`, which `DobbyLines` renders.

### [NIT] View doc names only beam.max_runs

**Location:** internal/dobbyengine/view.go:12
**Issue:** The type now also carries `HubMaxRuns`.

### [NIT] overview.md understates what the hub cap counts

**Location:** docs/overview.md:503
**Issue:** "max runs across every beam" leaves out the prime's runs and the per-machine scope.

## Rejected

- Header and wait-reason rendering in `DobbyLines`: human-read output, exempt from tests per the repository's testing rule.
- `docs/overview.md:881` naming only `beam.max_runs` for the front task: incomplete but not false, and F11 may change the exemption it describes.
