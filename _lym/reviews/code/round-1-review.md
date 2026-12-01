---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/battencli/dobbynotice.go#ArbiterStrandLive
    summary: A batten run's own arbiter runs in the prime's reed session under a name with no slug segment, so the lookup by slug never sees it and D4's and D5's live-strand guard is dead for batten runs.
    fix: "In internal/battencli/dobbynotice.go ArbiterStrandLive, when battenRun is set call shuttleengine.LiveStrandsOf with an empty slug instead of slug, so the prime's two-segment `<shortname>:arbiter` strands match (agentname.Parse leaves Slug empty for a two-segment name, and LiveStrandsOf compares name.Slug with the slug it is given). Any live prime arbiter then counts as live, since the prime's name carries no run; this errs toward no chase, which is the side D4 asks for. Update the LiveStrandsOf doc comment in internal/shuttleengine/livestrands.go to say an empty slug selects the prime's own strands, and the ArbiterStrandLive doc comment to say a batten run counts any live arbiter of the prime. Add a TestLiveStrandsOf row whose status holds a live `ly:arbiter` and asks for slug \"\", wanting [\"ly:arbiter\"]. Unverified: whether any role other than a batten run's arbiter spawns an arbiter-role strand in the prime session; such a strand would only hold a batten stall off."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/stopstall.go#readStopStall
    summary: A failed arbiter-attempt or arbiter-strand read now returns ok false for every halted stop, stamped ones included, so it suppresses the existing settle orch chase and the settle operator severe post that the decision record says stay unchanged.
    fix: "In internal/dobbyengine/stopstall.go readStopStall, let a halt stamped with any settle value survive a failed read: compute stamped := reading.Halt.Settle != \"\" before the Arbiters call, and on the Arbiters error and on a settlingLive result whose ok is false, log through severeFailures as now and return nil, stamped instead of nil, false. An unstamped stop keeps ok false, so its recorded memory is kept. In internal/dobbyengine/severe_test.go give severeFake an arbitersErr and an arbiterLiveErr field returned by the Arbiters and ArbiterLive seams, and add rows to TestSevereHalts_UnsettledHalt: a halt stamped orch whose Arbiters read fails is still chased with the orchHalt line, and a halt stamped operator whose Arbiters read fails is still posted with the operatorPost line."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/battencli/dobbynotice.go#BattenRunHalt
    summary: The production readers behind the batten-run reads, BattenRunHalt, ArbiterAttempts and ArbiterStrandLive, have no test, so a read of the pair's directory or session for a batten run, or a wrong stop-key field mapping, breaks nothing.
    fix: "In internal/battencli/dobbynotice_test.go add a table-driven test of BattenRunHalt and ArbiterAttempts over a prime built the way the file's existing readNoticeChild tests build theirs: write the batten run's status and stop record in prime with shedrun.StatusFile and shedrun.StopRecordFile over prime and the slug through their real writers, and an attempt with loomengine.WriteArbiterAttempt under shedrun.ArbiterDir(prime, slug). Assert that BattenRunHalt returns the stamped halt facts, that a running status returns none, and that an unreadable stop record returns an error; assert that ArbiterAttempts(prime, slug, true) returns the attempt with Row, HistoryLen and State taken from its stop key and Settled false, then true once loomengine.WriteArbiterEnvelope writes its envelope. Use the tier the file's existing tests require. Unverified: which helper those tests use to build a prime, which the fixer reads in the file."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/role-autonomy.md:66
    summary: The orch's Chases contract still lists only the settle orch halt, the dead driver and the open question as what a dobby chase line names, all after beam.halt_chase_min, and omits the arbiter stall, the unsettled-halt stall and batten-row halts the diff now chases.
    fix: "In contracts/orchrole/role-autonomy.md § Chases, widen the first sentence's list: a `[dobby chase]` line also names an arbiter attempt at a halted stop left with no driver and no live arbiter, chased once the driver start grace of awake time has passed, and a halt with no settle stamp that nothing works to settle, chased after `beam.halt_chase_min` of awake time; state that a run halted at one of its own batten rows is chased the same way. Keep each sentence on its own line."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: lens:code-affected-set
    location: internal/dobbyengine/stopstall.go#readStopStall
    summary: The record frames issue 319 as a bug and the change description says this change addresses it, yet no commit carries a Root-Cause trailer, and this part only reports the stall while the render failure the record names as the root cause belongs to D2 and D3.
    fix: "Leave the code as it is. The run's parent rules on it: either record the `No bug fixed` entry, since this part detects and chases the stall and removes no defect, or name the defect this diff removes so a commit can carry a Root-Cause trailer naming it."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/template.yaml:16
    summary: The halt_chase_min comment lists the stalls it times without the unsettled-halt stall, and implies every chased stall waits it though the arbiter stall waits the driver start grace.
    fix: "In internal/dobbyengine/template.yaml, extend the halt_chase_min comment's list with a halt no hand-back stamped with who settles it, counted in awake time, and add that an arbiter attempt left without a driver is chased after the driver start grace instead. Read the HaltChaseMin field comment in internal/dobbyengine/config.go and widen it the same way if it lists the stalls."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/stopstall.go:117
    summary: The unsettled-halt key leaves out the folded repeats, so a resume and re-halt at the same row that folds into the same history entry between probe ticks carries over the already-chased stall and the new halt gets no chase.
    fix: "In internal/dobbyengine/stopstall.go readStopStall, build the unsettled key as fmt.Sprintf(\"unsettled-%s-%d-%d\", reading.CurrentProducer, reading.HistoryLen, reading.LastRepeats), update the StallState.Key doc comment in severe.go to `unsettled-<row>-<history length>-<repeats>`, and update the expected keys in TestSevereHalts_UnsettledHalt to carry the repeats the fixtures set (zero)."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/severe_test.go#TestSevereHalts_UnsettledHalt
    summary: Several added behaviours have no failing row - the arbiter stall's precedence over a settle orch halt, the unsettled stall's awake-time count for its chase and its severe post, the arbiter stall's severe post under full, and the parent-decision suffix on an unsettled chase line.
    fix: "Add rows: in TestSevereHalts_ArbiterStall, an orphaned attempt beside a halt stamped orch (f.child.Halt set to a HaltReading with Settle orch and a key) is chased with the arbiter line and not the orch-halt line, and under s.level AutonomyFull an arbiter stall is posted with a `[operator] severe halt task arbiter-Code-Review-1: blocked at Code-Review with its arbiter missing for ...` line one beam.halt_chase_min after its chase; in TestSevereHalts_UnsettledHalt, a machine sleep (h.clock.suspend) inside the interval delays the chase by the sleep, and with s.decision true the unsettled line ends with the `lym loom resume` suffix. Write each expected line as a literal."
---

### [BLOCKING] A batten run's own arbiter never reads live

**Location:** `internal/battencli/dobbynotice.go#ArbiterStrandLive`

**Issue:** For a batten run the lookup reads the prime's reed session, where batten spawns its agents (`internal/battencli/drive.go:535`).
The prime's geometry leaves `NameSlug` empty (`internal/hubgeom/hubgeom.go:45`), and reed forms a strand name from `agentname.Format(shortname, NameSlug, role)` (`internal/reedengine/strand.go:246`), so the batten run's arbiter is `<shortname>:arbiter`.
`LiveStrandsOf` parses that to an empty `Slug` and skips it, because it compares against the run's slug (`internal/shuttleengine/livestrands.go:34`).
So the guard that keeps a spawned, unrecorded arbiter from being settled twice never fires for batten runs, and the orch is told to settle a stop the arbiter may still be settling.
The same blind spot affects batten-run unsettled-halt stalls.

### [MEDIUM] A failed arbiter read now blocks the existing halt chase and operator post

**Location:** `internal/dobbyengine/stopstall.go#readStopStall`

**Issue:** `readStopStall` reads the arbiter attempts of every halted stop before it checks the stamp.
A failed read returns `ok` false, and `severeRun` then returns the recorded memory before the `settle: operator` post and the `settle: orch` halt chase.
`ListArbiterAttempts` fails on any attempt directory whose `attempt.json` does not read (`internal/loomengine/arbiter.go:99`).
The record's Constraints say the task "changes nothing else in those three".

### [MEDIUM] The batten-run production readers are untested

**Location:** `internal/battencli/dobbynotice.go#BattenRunHalt`

**Issue:** The dobbyengine rows feed hand-written `battenAttempts` and `battenHalt` through fakes.
No test drives `BattenRunHalt`, `ArbiterAttempts` or `ArbiterStrandLive`.
So the choice of the prime's directories and session for a batten run, and the stop-key field mapping, are not covered.
F1 shows such a defect passing.

### [MEDIUM] The orch's Chases contract describes the old set of chases

**Location:** `contracts/orchrole/role-autonomy.md:66`

**Issue:** The contract tells the orch that a `[dobby chase]` line names one of three stalls left for `beam.halt_chase_min` minutes.
The diff adds two stall kinds with their own lines, one of them chased after the one-minute start grace, and it chases batten-row halts.

### [MEDIUM] No Root-Cause trailer, and no record that this part fixes no bug

**Location:** `internal/dobbyengine/stopstall.go#readStopStall`

**Issue:** The record's Constraints treat issue #319 as a bug and name the root cause, a render failure that D2 and D3 hold.
This part chases the resulting stall and removes no defect, so no Root-Cause trailer can name a defect the diff touches.
The ruling belongs to the parent.

### [LOW] The halt_chase_min template comment misses the new stalls

**Location:** `internal/dobbyengine/template.yaml:16`

**Issue:** The comment lists the three old stalls as what the interval times, though the unsettled-halt stall now waits it and the arbiter stall does not.

### [LOW] The unsettled-halt key ignores folded repeats

**Location:** `internal/dobbyengine/stopstall.go:117`

**Issue:** A re-halt that folds into the same history entry between two probe ticks keeps the key, so the chased stall carries over and the new halt is not chased.

### [LOW] Added dobbyengine behaviours with no failing row

**Location:** `internal/dobbyengine/severe_test.go#TestSevereHalts_UnsettledHalt`

**Issue:** Swapping the arbiter and orch-halt cases in `readRunStall`, counting wall time for the unsettled stall, or dropping the arbiter case of `stallPostLine` or the decision suffix on the unsettled line breaks no test.

## Rejected

- code-scope NIT, the parent-decision suffix on the unsettled chase line: an unstamped halt can be resumed by a parent decision as a stamped one can, and the D9 text the entry cites is not in the record, so no unlicensed scope is established.
- code-tests NIT, four unsettled rows differing only in row and state: the acceptance criteria name each of these rows.
- code-tests LOW, untested failure paths of the new seams: folded into F2, whose fix adds the rows that matter, a stamped halt surviving a failed read.
- code-tests LOW, `ArbiterStrandLive`'s session choice: folded into F1 and F3.
- code-correctness note, an absent batten status reads as an unstamped halt: the lens itself judged it transient and raised nothing.
