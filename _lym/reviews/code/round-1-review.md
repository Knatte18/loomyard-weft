---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/dobbyrunwatch.go#arbiterHoldsChildStop
    summary: The run watch takes the stop's start from the child status file's current modification time, so a same-state rewrite during the stop (a pause request, RecordResumer's PendingBy) moves it past the park marker and the hand-on, and the line stays withheld until a fresh backstop while batten's own notice, keyed on its first-sight episode start, is no longer held.
    fix: "In arbiterHoldsChildStop, take since (and offSeen) from batten's own persisted notice episode instead of the status file's mtime. Batten keeps them in its InnerRun memory record (internal/battenshed/innerrun_memory.go, memoryEpisode Since and ArbiterOffAt, file innerRunMemoryFile(scratchDir, producer)). Add an exported reader in battenshed beside RespawnCapReached, which already takes (scratchDir, producer), returning the episode's state, since and arbiterOffAt; call it from arbiterHoldsChildStop over the batten run's scratch dir for slug, use its since and arbiterOffAt when its state equals status.State, and fall back to the status file's mtime with a zero offSeen only when the record is absent or names another state. Unverified: the exact scratch dir and producer name batten passes for a run (read innerRunProducer's construction for scratchDir and name before wiring), and that the memory record is readable without batten's memory lock."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/runwatch.go#arbiterHoldsStop
    summary: The hold is asked whenever the child reads halted, so a stop the arbiter does not settle, such as batten failed or the run paused, cancelling or cancelled, is withheld from the orch until the child's arbiter hold ends, up to the arbiter's timeout plus noticeReportWait.
    fix: "In arbiterHoldsStop, return false unless the child's halt is the only cause of the stop: also require reading.BattenState == runStateRunning, and require runfsm.State(reading.Run) to be none of runfsm.Paused, runfsm.Cancelling and runfsm.Cancelled. Keep runfsm.Halted allowed, since runfsm derives Halted from a blocked or awaiting child (internal/runfsm/state.go:141-148), which is the held case itself. Update the function's doc comment and the doc.go bullet to say only a stop the child's halt alone makes is asked about. Add one TestRunWatch row: arbiterHolds true, child awaiting at Code-Bouncer, the run view paused (or batten failed), and want the line told on that tick."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/beamcli/dobbyrunwatch.go#arbiterHoldsChildStop
    summary: The real reader of the arbiter's hold, which carries the fix for the bug that was seen, has no test; the engine tests fake the seam, so a break in its status filter, its since, or its park-marker reading goes uncaught.
    fix: "Add one table test in internal/beamcli that drives arbiterHoldsChildStop over a hub fixture's task pair holding a real awaiting status file at shedrun.StatusFile(pair, shedrun.SelfRunID) with the arbiter on and spawns left. Rows: no park marker gives held; a park marker written after the status file gives not held; a park marker older than the status file still gives held; a running status gives not held. Unverified: that a hubforge fixture in beamcli's tests builds a pair lymcwd.NamedWorktree resolves, with the shed config and arbiter attempt directory arbiterstop.HoldReading reads; if none does, build that fixture in the test-support package the repository uses for pairs."
---

### [MEDIUM] The run watch's stop start moves with any rewrite of the status file

**Location:** `internal/beamcli/dobbyrunwatch.go#arbiterHoldsChildStop`

**Issue:** `since` is the status file's modification time at each read (`dobbyrunwatch.go:93`).
Batten's episode start is the file's time at the first sight of the state and does not move on a same-state rewrite (`internal/battenshed/notice.go:202-204`).
The status file is rewritten in place during a stop: a pause request sets `PauseRequested` (`internal/shedverbs/pause.go:129`), and `RecordResumer` sets `PendingBy` on a blocked or awaiting status (`internal/shedengine/goto.go:335-353`).
After such a rewrite the park marker and `HandOnAt` are older than `since`, so `StopHold` ignores both (`internal/battenshed/stophold.go:67,73`) and holds until the new backstop.
The summary's claim that the run watch and batten judge the hold by one rule over the same facts does not hold in this case.

### [MEDIUM] The arbiter's hold withholds stops the arbiter does not settle

**Location:** `internal/dobbyengine/runwatch.go#arbiterHoldsStop`

**Issue:** `arbiterHoldsStop` asks only whether the child reads halted (`runwatch.go:276-279`).
`watchStop` also counts batten not running and a paused, cancelling or cancelled run as stops (`runwatch.go:295-305`).
While the child's stop is held, a line about any of these waits for the hold to end, though no arbiter acts on it.

### [MEDIUM] The hub reader of the arbiter's hold is untested

**Location:** `internal/beamcli/dobbyrunwatch.go#arbiterHoldsChildStop`

**Issue:** No test under `internal/` names `arbiterHoldsChildStop`, `runWatchDeps` or `modTimeIfPresent`.
The `TestRunWatch` rows fake `ArbiterHolds` (`internal/dobbyengine/runwatch_test.go:94`), and `TestNotice_EligibleStopHold` drives batten's own facts.
A break in the reader either brings the seen bug back or holds a stop's line until the backstop.

## Rejected

- code-scope's LOW finding on `runwatch.go:204-215`, that the run watch line told after a hand-on carries no arbiter question: the goal's "then with the arbiter's question" is met by the driver's hand-back, which carries the question (`internal/sheddriver/arbitrate.go`, `handBackAs` on a hand-on). The run watch line is a status line on its own channel, which the record asks only to hold while the arbiter holds the stop, and that the change does.
