---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/battencli/dobbyreads.go:593
    summary: childDriverRecords adds a new bare "shuttle" literal for the shuttle config module name, which PATTERN-code-conventions forbids where a named source exists
    fix: "In internal/battencli/dobbyreads.go:593, replace the literal argument \"shuttle\" with shuttleengine.ConfigSpec().Name, so the line reads `cfg, err := shuttleengine.LoadConfig(fabricengine.ConfigDirs(pair), shuttleengine.ConfigSpec().Name)`. ConfigSpec is exported from internal/shuttleengine/config.go:172 and is already used this way at internal/strandbroker/handlerfacts.go:64; battencli already imports shuttleengine."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/battenshed/innerrun_haltquiet.go#lastSeen
    summary: A failing Session reading (shuttle config load or run-root ReadDir) now fails DriverLive and strandSeenSinceNone even when the waiter's beat alone decides, so a case that skipped probe passes before now gets one at every tick; the config load and scan also run every tick when the beat suffices
    fix: "In internal/battenshed/innerrun_haltquiet.go, let the beat decide before Session is called. In DriverLive, read the beat with shedverbs.ReadDriverBeat and return true when it is found and within shedverbs.DriverBeatStale of now (same two-sided age test as today); only otherwise call driver.Session() and apply the same age test to its time, returning its error. In strandSeenSinceNone, read the beat first and return true when it is newer than the revived marker; only otherwise call driver.Session() and compare its time with the marker. Drop lastSeen if neither caller needs it afterwards. A Session error is then returned only when the beat did not already decide, which is the case the beat alone also read as not live or not seen. Add a sessionErr field to the table of TestHaltQuiet_ReadsWhetherAHaltsPassHasWorkBeforeItsReStep (internal/battenshed/innerrun_halted_test.go), have the row's session func return it, and add a row with passes 1, beatAt time.Hour and a non-nil sessionErr: the beat is newer than the marker, so HaltQuiet must return false with a nil error. Unverified: that the row fails on the current code, where the session error is returned instead."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/battenshed/innerrun_haltquiet.go#DriverLive
    summary: Case 1 of the Goal is closed only while hook writes come less than shedverbs.DriverBeatStale (90s) apart; a driver handling a yield or error stop that runs one tool call longer than that, such as lym gate test, writes no hook record until it ends, so the dobby gives a probe pass at every probe tick for that call
    fix: "No hook on either engine fires during a tool call (claude touches the stamp only at PostToolUse, PreCompact and PostCompact, internal/shuttleengine/claudeengine/settings.go buildSettings; codex only at PostToolUse, internal/shuttleengine/codexengine/command.go hookSettings), so no fixer change closes this gap with the records this diff reads. The parent chooses: (a) accept the gap for tool calls longer than shedverbs.DriverBeatStale, and have the fixer state it in the change description's Design decisions and in the DriverRecords.Session doc; or (b) build a record that a running tool call keeps fresh, which needs a design outside these hook files."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/passes.go:72
    summary: Prose outside the diff still says the driver beat alone decides whether a child drives, and driveFacts.beatLive misnames the fact DriverLive now sets
    fix: "In internal/dobbyengine/passes.go:72 replace `or its driver beat is live` with `or its driver records are live`, and replace line 75 with `The records are live while a loop waiter runs or the llm driver session's hooks write, and for the stale window after.` In internal/dobbyengine/doc.go:94 replace `its run lock or its live driver beat` with `its run lock or its live driver records`. In internal/battencli/dobbyreadrules.go rename the field beatLive to driverLive (lines 15, 16, 23) with the doc `driverLive reports that the child's driver records are live: its waiter's beat or its llm driver session's hook writes.`; rename the use at internal/battencli/dobbyreads.go:562 and in internal/battencli/dobbyreadrules_test.go:25, where the row name ADeadDriverWithALiveBeat may become ADeadDriverWithLiveDriverRecords."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/battenshed/innerrun_haltquiet.go:29
    summary: The new docs and the change description claim the hooks write the run files for the session's whole life, at each compaction, and that a long gap costs one probe; idle sessions and running tool calls write nothing, codex has no compaction hook, and the dobby probes at every probe tick while the reading is stale
    fix: "Make the claims match the writers. internal/battenshed/innerrun_haltquiet.go:29-30: replace `The hooks write them for the session's whole life, so they show` with `The hooks write them as the session works: at its start and end, at each prompt and turn end, and after each tool call. So they show`, and keep the rest of the sentence. internal/battenshed/doc.go:72: replace `write for that session's whole life` with `write as that session works`. internal/shuttleengine/activity.go:183: replace the sentence with `The engines' hooks write those files as the session works: at its start, at each prompt and turn end, and after each tool call.`; it then names no hook an engine lacks. _lym/landing/summary.md line 38: replace `If a driver thinks longer than that between tool calls, the dobby probes once, the same cost it paid before.` with a sentence saying that while a driver thinks or runs one tool call longer than that, the dobby gives a probe pass at each probe tick until the next hook write, as it did before this change; and in the paragraph above it replace `for the whole life of the session` with `as the session works`. The commit message cannot be amended; leave it."
---

### [BLOCKING] New bare "shuttle" config module literal

**Location:** `internal/battencli/dobbyreads.go:593`

**Issue:** `childDriverRecords` calls `shuttleengine.LoadConfig(fabricengine.ConfigDirs(pair), "shuttle")`.
PATTERN-code-conventions states that a name that can go stale is one named constant (`pattern/PATTERN-code-conventions.md:11`) and that an existing literal is debt a change never adds to (`:29`).
`shuttleengine.ConfigSpec().Name` already names the module and is used that way at `internal/strandbroker/handlerfacts.go:64`.
A listed constraint's violation is BLOCKING under this round's rules.

### [MEDIUM] A Session read failure hides a beat that alone decides

**Location:** `internal/battenshed/innerrun_haltquiet.go#lastSeen`

**Issue:** `lastSeen` reads the beat, then always calls `d.Session()` and returns its error (`innerrun_haltquiet.go:35-47`).
`childDriverRecords` makes that call load the pair's shuttle config and scan the run-directory root (`dobbyreads.go:589-597`).
When either fails, `DriverLive` and `strandSeenSinceNone` return the error, and the callers at `dobbyreads.go:431-446` log it and leave `ChildDriving` and `ChildHaltQuiet` false.
Before this change a fresh waiter beat skipped the probe pass and a beat newer than the marker unspent the revive; now the same beat is lost to an unrelated read failure, and the dobby probes at every tick.
The load and scan also run every tick for every running or halted child, even when the cheaper beat stat already decides.

### [MEDIUM] Long tool calls during yield handling still read as not driving

**Location:** `internal/battenshed/innerrun_haltquiet.go#DriverLive`

**Issue:** The Goal's first case is a driver handling a yielded step or loop error stop.
The session's records refresh only at hook events: claude touches the activity stamp at PostToolUse, PreCompact and PostCompact and records prompt, stop, notification and session events (`claudeengine/settings.go` `buildSettings`); codex touches it only at PostToolUse (`codexengine/command.go` `hookSettings`).
No hook fires while one tool call runs, so a call longer than `shedverbs.DriverBeatStale` (90 seconds, `shedverbs/loopwait.go:41`), such as a gate run, lets the reading go stale.
`dobbyengine/passes.go:232` then gives the probe pass at each probe tick until the call ends.
The change description's Design decisions name long thinking but not long tool calls.
Closing this needs a record no current hook writes, so it is the parent's call.

### [MEDIUM] Docs outside the diff still say the beat alone decides

**Location:** `internal/dobbyengine/passes.go:72`

**Issue:** `RunView.ChildDriving`'s doc says the child drives when its driver beat is live, and it says "The beat is live only while a loop waiter runs and for the beat's stale window after it." (`passes.go:72-75`).
`dobbyengine/doc.go:94` says the same.
`driveFacts.beatLive` says "the child's driver beat is live" (`battencli/dobbyreadrules.go:15`), but `dobbyreads.go:558-562` now sets it from `DriverLive` over the beat and the session's hook writes.

### [LOW] Claims about when the hooks write overstate them

**Location:** `internal/battenshed/innerrun_haltquiet.go:29`

**Issue:** The `DriverRecords.Session` doc and `battenshed/doc.go:72` say the hooks write the run files for the session's whole life.
`shuttleengine/activity.go:183` lists compaction among the writes on every engine.
The change description says the hooks write "for the whole life of the session", and that a long gap means "the dobby probes once, the same cost it paid before".
An idle session and a running tool call write nothing, as the summary's own design note admits for the idle case.
Codex installs no compaction hook (`codexengine/command.go` `recordedHookEvents`, `hookSettings`).
`passes.go:232` probes at each probe tick while the reading is stale, so a long gap costs more than one probe.

## Rejected

- code-scope F1, keeping the beat beside the session record rather than reading the session record in place of it: the beat is the only record a Go driver writes, and the only one written while a session idles on its waiter, as the change description's Design decisions say. Dropping it would break the running-child skip for a Go driver, so reading both is the sound way to make the change the entry asks for.
- code-correctness F3, a late claude SessionEnd write after the strand's reed row is gone: when a pass writes the none marker inside that window, the next pass finds no strand again and rewrites the marker (`innerrun_haltquiet.go` `reviveDeadDriver`). The cost is one extra pass, and no state is left wrong.
- The wiring of `childDriverRecords` has no test that fails on a wrong anchor or predicate, and `DriverLive` has none over a session record: a missing test for one case is no finding unless the case broke before or guards something critical, and a wrong reading costs probe passes, not data or run state. The anchor and predicate were checked against the driver's runner (`loomcli/wiring.go:660-670`, `hubgeom.go:126`, `strandbroker/handlereffects.go:155`) and agree.

## Focus departures

None. Each focus entry was settled:
the writers of the events file and stamp on both engines (F3, F5, the SessionEnd case under Rejected);
the driver's run directory, which lies under the root `childDriverRecords` resolves both untented and tented, and the orphan sweep, which removes a dead driver's directory only once its strand is gone from reed state, as the change description says;
both Goal cases end to end (case two is closed; case one has the tool-call gap in F3);
the new read's failure behaviour and ordering (F2);
test coverage of the wiring (under Rejected);
the stale prose outside the diff (F4).
