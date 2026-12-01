---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: internal/gatecli/farmroute.go:79
    summary: lym gate red-first tier runs go to the farm, where its -overlay file of caller paths does not exist, and the failure has no local rerun
    fix: "In `farmRoute`, return false when the call's own words hold an overlay flag, such as `!slices.ContainsFunc(e.request.args, func(arg string) bool { return testFlagName(arg) == \"overlay\" })`, so a red-first call and a hand `-- -overlay=...` stay local. Add a stay-local row for it, and say so in the farm paragraph of internal/gatecli/doc.go."
    origin: lens:code-scope
  - id: F2
    severity: BLOCKING
    class: consistency
    location: internal/farmserve/runsession.go:25
    summary: "PATTERN-code-conventions: the runner mode word is declared twice, as farmserve's runnerMode and cmd/lymfarm's runMode"
    fix: "Export one constant from internal/farmserve (`RunnerMode = \"run\"`), use it in `runCommands`, and define `runMode` in cmd/lymfarm/main.go as `farmserve.RunnerMode` or use the exported constant directly. cmd/lymfarm already imports farmserve."
    origin: lens:code-affected-set
  - id: F3
    severity: BLOCKING
    class: consistency
    location: internal/gatecli/doc.go:425
    summary: "PATTERN-config-key-names: the new farm paragraph names the config keys shared_build and memory_mb without their full form"
    fix: "Replace \"sets neither `shared_build` nor `memory_mb`\" with \"sets neither `gate.tiers.<tier>.shared_build` nor `gate.tiers.<tier>.memory_mb`\"."
    origin: lens:code-affected-set
  - id: F4
    severity: BLOCKING
    class: consistency
    location: internal/farmlisten/accept.go:177
    summary: "PATTERN-child-processes log levels: a refused second farm redials about once a second and each redial logs a Warn with no state change"
    fix: "In `hub.hold`, remember on the held farm which machine was last refused (a field of `heldFarm`, guarded by `h.mu`). Log Warn only when the refused machine differs from it, and Debug for each repeat. The state record's `Refused` can still be written as now. Extend the ASecondFarmIsClosedAndRecordedAsRefused subtest only if a log can be observed there; whether it can is unverified."
    origin: lens:code-correctness
  - id: F5
    severity: BLOCKING
    class: decision
    location: internal/gatecli/farmattempt_test.go:98
    summary: "PATTERN-test-stand-ins: new tests hand-script other repository modules (a fake farmLease for gateslot, a scripted farm end for farmserve, a scripted caller end for farmlisten)"
    fix: "Choose one. (a) Build what is missing: move the behaviours of `scriptedLease`, `trackedLease` and `scriptedLeaser` (internal/gatecli), of the scripted farm ends in internal/farmlisten/relay_test.go and socket_test.go, and of `connectCaller` in internal/farmserve/runsession_integration_linux_test.go to tests that drive the real listener and server, as internal/gatecli/farmrun_integration_linux_test.go does. Cases the real modules cannot be driven into, such as low free space during a run or a shortage, move to the owning package's own tests; whether every case can be provoked is unverified. (b) Accept the gap: the plan cards 8, 9, 11 and 12 ask for these fakes, while the decision record says tests drive the server and listener for real, so the parent rules whether they stay."
    origin: lens:code-affected-set
  - id: F6
    severity: MEDIUM
    class: design
    location: internal/gatecli/farmattempt.go:180
    summary: a run request over the 64 KiB frame cap (the whole environment repeated per command) fails on every call as a no-verdict attempt plus local rerun
    fix: "In `runFarmAttempt`, after `InfoExclude` and `ExcludesFile` are set, marshal `farmRequest` and, when it is longer than `farmwire.MaxFrameBytes`, return `tierResult{fallback: ...}` naming the size and the cap, so the tier runs locally with one line and no no-verdict record. To keep many-invocation tiers on the farm, also send the shared environment once in the request instead of on every `TierCommand` (update the runner and the field-name rows of TestDecodePairing). Add a TestRunFarmAttempt row for the oversized request."
    origin: lens:code-correctness
  - id: F7
    severity: MEDIUM
    class: design
    location: internal/gatecli/farm.go:300
    summary: lym gate status shows up true for a held farm of another protocol version, which is never given a lease
    fix: "In `farmDownReason`, after the no-farm case, return a reason when `record.Farms[0].Protocol != farmwire.ProtocolVersion`, naming both versions and the way forward (paste a fresh `lym gate farm pair` command on the farm). The rows of TestFarmStatusReadsALiveListenerByItsLock build farms with Protocol 0, so give `connected` the current version and add a row for another one."
    origin: lens:code-correctness
  - id: F8
    severity: MEDIUM
    class: consistency
    location: cmd/lym/checkedcall_test.go:36
    summary: the pinned raw-git site count of internal/gitrepo is widened from 4 to 5 and no commit of the range carries a Loosened-Check trailer
    fix: "Put a `Loosened-Check:` trailer on the fix commit naming `checkedCallPinnedRawSites` internal/gitrepo 4 to 5 and its measured cause: one new raw `r.run` call, in `ExcludePatterns`, whose `git config --get` exits 1 for an unset key."
    origin: lens:code-affected-set
  - id: F9
    severity: MEDIUM
    class: design
    location: internal/gatecli/farmrun_integration_linux_test.go
    summary: no test fails if the caller's exclude patterns are dropped on the way to the farm
    fix: "In TestFarmRunSeesTheWorktree, add a pattern to the prime's `info/exclude` and one to a `core.excludesFile`, have the farm test write one new file matching each, and assert the stray-file line names neither."
    origin: lens:code-tests
  - id: F10
    severity: MEDIUM
    class: design
    location: internal/farmserve/runner_integration_linux_test.go
    summary: no test pins that the runner applies the sent CPU watchdog and memory guard settings
    fix: "Add TestRunnerMode rows that send `MemoryGuarding` with a small `MemoryQuitBytes`, and `Watching` with a short busy window, over a command the guard acts on, and assert the kill in the result or output. Which processes each guard matches, and so what the command must be, is unverified; internal/gaterun/memoryguard.go and watchdog.go were not read."
    origin: lens:code-tests
  - id: F11
    severity: MEDIUM
    class: design
    location: internal/gatecli/farmrun_integration_linux_test.go
    summary: no test pins that a lost connection makes the server end the caller's runs and remove their run directories
    fix: "Add a tier1 case beside the farm run tests: start a run through `startLeaseRun` that writes its pid and sleeps, then end the listener with `rig.endListener` while the farm server stays alive, and assert with `eventually` that the pid is gone and the run directory is removed from the server's RAM root."
    origin: lens:code-tests
  - id: F12
    severity: MEDIUM
    class: design
    location: internal/gatecli/farmrun_integration_linux_test.go
    summary: no test pins that replacing a listener with an active run waits for its drain instead of cutting the run
    fix: "In TestFarmListenerStartsOnceAndDrains or beside it, with a run held through `startLeaseRun`, set `gate.farm.listen` to another free port and run `lym gate farm pair` aside; assert the held run reaches its result and pair returns only after, with a new listener on the new port."
    origin: lens:code-tests
  - id: F13
    severity: MEDIUM
    class: design
    location: internal/gatecli/farmattempt_test.go
    summary: the process-cap and memory-cap mapping, a call cancelled mid-attempt and a lease error after the tree was sent are unpinned
    fix: "Add TestRunFarmAttempt rows: a result with `ProcessCap` and one with `MemoryCap` print their line and mark the result; a context cancelled during `Run` gives noVerdict naming the cancel; an error from `Run` after the tree function returned gives the outcome the code intends. These rows use the fake F5 questions; if F5 is settled by dropping it, add them wherever the behaviour moves."
    origin: lens:code-tests
  - id: F14
    severity: MEDIUM
    class: design
    location: internal/gatecli/farmroute_test.go
    summary: no test pins the lease request's slot count and priority, a farm pass reaching the green record, or the phase and Started hooks on the farm path
    fix: "Have `scriptedLeaser.Request` keep its request and assert Slots and Priority; set `request.phase` and `request.observer` in the test's execution and assert their calls; in the tier1 farm tests, run a clean committed tree on the farm twice and assert the second call carries the tier. That the rig's tree can be made clean for the carry is unverified. The fake is the one F5 questions."
    origin: lens:code-tests
  - id: F15
    severity: LOW
    class: design
    location: internal/farmlisten/socket.go:209
    summary: a farm connection lost during the tree upload is recorded as a no-verdict attempt, though nothing ran and D17 counts a failed tree send as a pre-run failure
    fix: "Where `relay.start` fails in `serveClient`, tell a failure to send to the farm (or a closed `relay.farm.lost`) apart from a failure of the client's own stream, and for it call `client.refuse` with a reason naming the lost farm connection instead of `client.finish(nil)`, so `FarmLease.Run` returns a refusal and the tier falls back. A send can fail before `lost` is closed, so mark the send errors in `upload`. Add a TestRunRelay or TestSocket row."
    origin: lens:code-correctness
  - id: F16
    severity: LOW
    class: design
    location: internal/farmlisten/relay.go:200
    summary: the farm's empty end of a run with no result is logged as an undecodable result and discards the output still buffered
    fix: "In `runRelay.end`, treat an empty body as an end with no result: under `r.mu` set `ended` with a nil result and `signal()`, so `drain` writes what is buffered before it closes; keep the Warn for a non-empty body that does not decode."
    origin: lens:code-correctness
  - id: F17
    severity: LOW
    class: design
    location: internal/gatecli/farmroute.go:109
    summary: a wait for farm slots is reported as the local slots phase, so a capped call says no gate slot is free and names local holders or none
    fix: "Give `runPhase` a field naming the farm host, set it in `acquireFarm`, and have `answerRunGoing` in detachfront.go say the run waits for the farm's slots, without the local pool's holders, when it is set. How the phase is persisted and printed was not read."
    origin: lens:code-affected-set
  - id: F18
    severity: LOW
    class: design
    location: internal/gatecli/farmroute.go:146
    summary: on a fallback after the lease, observer.Started is called by runFarm and again by runWithSlots for the same tier run
    fix: "Record on the execution that `Started` was already called for this run when `runFarm` returns a fallback, and have `runWithSlots` skip the second call; add a row asserting one call."
    origin: lens:code-correctness
  - id: F19
    severity: LOW
    class: design
    location: internal/gatecli/farmattempt.go:58
    summary: the stamped modified flag ignores core.excludesFile, so a clean worktree with a globally ignored file stamps modified true on the farm
    fix: "Derive `Modified` in `worktreeTree.Identity` from `git status --porcelain` run through git itself, which honours `core.excludesFile`, via a gitrepo method over `runChecked` (add it to `gitrepoPinnedRunBoundMethods`). Whether an existing method already does this is unverified."
    origin: lens:code-correctness
  - id: F20
    severity: LOW
    class: design
    location: internal/farmserve/runsession.go:91
    summary: global exclude patterns are written after the info/exclude patterns, inverting git's precedence on the farm
    fix: "Use `slices.Concat(request.ExcludesFile, request.InfoExclude)`, so the info/exclude lines come last and win."
    origin: lens:code-correctness
  - id: F21
    severity: LOW
    class: design
    location: internal/gitrepo/treestream.go:54
    summary: a tracked directory replaced by a symlink puts both the link and the old file paths in the tar, which the farm's unpack refuses
    fix: "In `WriteWorktreeTar` or `writeTarEntry`, skip a listed path any of whose parent components below the worktree root is a symlink (`os.Lstat` on each), and add the case to TestWorktreeTarAndExcludePatterns."
    origin: lens:code-correctness
  - id: F22
    severity: LOW
    class: design
    location: internal/gatecli/farmroute.go:197
    summary: the local slot wait of the rerun after a farm attempt is recorded in no run record, so gate report's wait totals miss it
    fix: "Time the `acquireSlot` call in `rerunAfterFarm` and carry that wait on the rerun's result, and have `execution.report` write it on a `Rerun` record when it is set instead of replacing it with `record.Start`."
    origin: lens:code-correctness
  - id: F23
    severity: LOW
    class: consistency
    location: internal/gatecli/farm.go:58
    summary: lym gate farm listen help still says it holds the connection of every farm and that status shows its farms
    fix: "Reword the Long text to say it holds one farm that proves it holds the hub's token and refuses a second while that one is connected, and that `lym gate status` shows the listener and that farm."
    origin: lens:code-affected-set
  - id: F24
    severity: LOW
    class: consistency
    location: pattern/PATTERN-gate-slot.md:9
    summary: the gate-slot background lists only local places a gate test runs and does not mention the farm lease or the per-machine slot count
    fix: "Add a bullet under Gate slot: a tier run on the farm holds a farm lease from `internal/gateslot`, and the slot count then holds per machine."
    origin: lens:code-affected-set
  - id: F25
    severity: LOW
    class: consistency
    location: internal/gaterun/attempt.go:156
    summary: attemptExitCode repeats the crash-signal list and exit-code rule of gatecli, and the two must agree for the caller to read a farm crash
    fix: "Declare the crash signals and the exit-code function once in internal/gaterun, exported, and have gatecli's `crashSignals` and `tierExitCodeOf` use them; gatecli already imports gaterun."
    origin: handler
  - id: F26
    severity: LOW
    class: design
    location: internal/farmlisten/socket_test.go
    summary: no test drives a failing tree function through the real FarmLease.Run
    fix: "Add a TestSocket row whose `tree` returns an error: `Run` returns that error with no result and the farm end receives FrameRunCancel."
    origin: lens:code-tests
  - id: F27
    severity: LOW
    class: design
    location: internal/gatecli/farmrun_integration_linux_test.go
    summary: no test fails if the farm unpack drops a legitimate symlink or an executable bit
    fix: "Add a symlink and an executable file to the fixture of TestFarmRunSeesTheWorktree and have its farm test assert the link target and the executable mode."
    origin: lens:code-tests
  - id: F28
    severity: LOW
    class: design
    location: internal/gatecli/farmroute_test.go
    summary: smaller added behaviours have no test (RunAttempt cancel and guard stop, spool write failure, oversized result, bounded result read, drain wake by file event, vstest stays local, second shortage or pressure stop on the farm rerun)
    fix: "Add rows to the existing tables: TestRunAttempt (caller cancel, guard stop between commands), TestRunSession (a spool that cannot be written, an escaped process holding the result pipe, an oversized result), TestSocket (a drain woken through DrainFiles), a vstest stay-local case, and TestRunFarmFallsBackAndRerunsLocally (a second shortage and a second pressure stop)."
    origin: lens:code-tests
  - id: F29
    severity: LOW
    class: design
    location: internal/gatecli/farmrun_integration_linux_test.go:504
    summary: the status test cannot tell a wait's recorded farm host from the local fallback, and the rerun-listing check does not show it is taken with the local slot held
    fix: "In the tier1 status test, write a wait with `gateslot.WriteWait` whose Host differs from this machine's name and assert `lym gate status` shows it. In TestRunFarmFallsBackAndRerunsLocally, have the `listUntracked` fake also check that `pool.Holders()` has one holder."
    origin: lens:code-tests
---

### [BLOCKING] red-first runs are sent to the farm

**Location:** `internal/gatecli/farmroute.go:79`
**Issue:** `red-first` runs its tiers through `runTest` with `-overlay=<file on this machine>` in the call's words (`redfirst.go`).
`farmRoute` excludes neither, `farmRunRequest` renders the flag unrewritten, and the overlay and base files are not in the tree.
The farm run fails as an ordinary verdict, so there is no local rerun and red-first reads it as unjudged.
D16 lets only `lym gate test` tier runs go to the farm.
Derived from the code, not run.

### [BLOCKING] The runner mode word is declared twice

**Location:** `internal/farmserve/runsession.go:25`
**Issue:** The server passes `runnerMode` and the program matches its own `runMode`, both the literal `run`.
`PATTERN-code-conventions` asks for one named constant.

### [BLOCKING] Bare config key names

**Location:** `internal/gatecli/doc.go:425`
**Issue:** `PATTERN-config-key-names` asks for `<module>.<dotted path>` in docs.

### [BLOCKING] A Warn every second for a refused farm

**Location:** `internal/farmlisten/accept.go:177`
**Issue:** A refused farm completed its handshake, so `dialLoop` resets its backoff and redials after the one-second floor.
Each redial reaches `hold`, which logs Warn again.
The log-level rule says a failure that repeats each tick logs Warn once per episode.

### [BLOCKING] New stand-ins for repository modules

**Location:** `internal/gatecli/farmattempt_test.go:98`
**Issue:** `PATTERN-test-stand-ins` says an interface the module under test declares does not make its fake the module's own, and no change adds a forbidden stand-in.
The plan cards ask for these fakes, so the constraint and the plan conflict, and the constraint wins.

### [MEDIUM] An oversized run request never reaches the farm and is never a fallback

**Location:** `internal/gatecli/farmattempt.go:180`
**Issue:** `FrameRunStart` is one frame, and `Conn.Send` refuses a body over the cap.
Each `TierCommand` carries the whole environment (about 6 KB in the reviewing session).
The listener then reports the run lost.

### [MEDIUM] Status shows an unusable farm as up

**Location:** `internal/gatecli/farm.go:300`
**Issue:** `newRelay` refuses every lease of a farm of another protocol, but `farmDownReason` never reads the protocol.

### [MEDIUM] A widened pin with no trailer

**Location:** `cmd/lym/checkedcall_test.go:36`
**Issue:** The plan asks for the new raw site, but the rubric still requires the `Loosened-Check:` trailer.

### [MEDIUM] Exclude patterns are unpinned end to end

**Location:** `internal/gatecli/farmrun_integration_linux_test.go`
**Issue:** The fake tree returns no patterns and no farm test sets one, so dropping them passes.

### [MEDIUM] The runner's guard settings are unpinned

**Location:** `internal/farmserve/runner_integration_linux_test.go`
**Issue:** Only the sample period (process cap) is exercised, so a farm run could be unguarded with every test passing.

### [MEDIUM] Server cleanup on a lost connection is unpinned

**Location:** `internal/gatecli/farmrun_integration_linux_test.go`
**Issue:** The cut-run test kills the whole farm process group, so the server's own cancel loop never runs.

### [MEDIUM] The drain wait on replacement is unpinned

**Location:** `internal/gatecli/farmrun_integration_linux_test.go`
**Issue:** No test replaces a listener while it relays a run.

### [MEDIUM] Farm attempt outcomes are unpinned

**Location:** `internal/gatecli/farmattempt_test.go`
**Issue:** No row sets a cap line, cancels the call or fails `Run` after the tree was sent.

### [MEDIUM] Lease request, carry and hooks are unpinned

**Location:** `internal/gatecli/farmroute_test.go`
**Issue:** The fake leaser ignores its request, and the execution has no green record, phase or observer.

### [LOW] A farm lost during upload is a no-verdict attempt

**Location:** `internal/farmlisten/socket.go:209`
**Issue:** The listener answers "lost", and `FarmLease.Run` drops the send error, so a record is written for a run that never started.

### [LOW] The empty run end drops buffered output

**Location:** `internal/farmlisten/relay.go:200`
**Issue:** `end` fails to decode the empty body and calls `close`, which clears the buffer.
The no-verdict log loses its tail.

### [LOW] A farm queue wait reads as a local slot wait

**Location:** `internal/gatecli/farmroute.go:109`
**Issue:** `answerRunGoing` reads the local pool's holders for any slots phase.

### [LOW] Started fires twice on a fallback

**Location:** `internal/gatecli/farmroute.go:146`
**Issue:** `runFarm` calls it before the attempt, and the local path calls it again.

### [LOW] Modified flag differs from a local build

**Location:** `internal/gatecli/farmattempt.go:58`
**Issue:** `WorktreeChangedFiles` applies `info/exclude` and `.gitignore` but not `core.excludesFile`.

### [LOW] Exclude precedence is inverted

**Location:** `internal/farmserve/runsession.go:91`
**Issue:** Later lines win in one exclude file, so a global pattern overrides an `info/exclude` negation.

### [LOW] A symlinked tracked directory breaks the unpack

**Location:** `internal/gitrepo/treestream.go:54`
**Issue:** `Lstat` of `dir/file` follows the parent link, and the unpack refuses a path through a symlink.

### [LOW] The rerun's slot wait is lost

**Location:** `internal/gatecli/farmroute.go:197`
**Issue:** `report` assumes the first record holds the slot wait, but here it holds only the farm wait.

### [LOW] Stale listen help

**Location:** `internal/gatecli/farm.go:58`
**Issue:** The listener now holds one farm.

### [LOW] Gate-slot background not updated

**Location:** `pattern/PATTERN-gate-slot.md:9`
**Issue:** Its list of places and "never runs more at once than its configured count" no longer cover a farm run.

### [LOW] Crash-signal rule written twice

**Location:** `internal/gaterun/attempt.go:156`
**Issue:** A signal added on one side only would make a farm crash read differently from a local one.

### [LOW] Failing tree send untested against the real client

**Location:** `internal/farmlisten/socket_test.go`
**Issue:** Losing the close in `FarmLease.Run` would hang a real call with every test passing.

### [LOW] Symlink and mode unpack untested

**Location:** `internal/gatecli/farmrun_integration_linux_test.go`
**Issue:** The unpack rows are refusals or an empty tar.

### [LOW] Smaller untested behaviours

**Location:** `internal/gatecli/farmroute_test.go`
**Issue:** The behaviours listed in the summary have no row.

### [LOW] Two assertions that cannot discriminate

**Location:** `internal/gatecli/farmrun_integration_linux_test.go:504`
**Issue:** The farm and the caller share a machine name, and the listing check records only that the farm lease ran.

## Rejected

- `Refused` is never cleared once the held farm leaves (code-correctness): card 8 defines it as the last farm refused.
- The phase says running while a fallback waits for local slots (code-correctness): `acquireSlot` sets the slots phase again, so only the doubled `Started` call is kept.
