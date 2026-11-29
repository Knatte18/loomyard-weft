---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:58
    summary: "D2 says replay runs the hidden lym hook verbs and that no bare lym from PATH runs, but those verbs are bare `lym` commands that D3's lym path seam never reaches; they are installed by default, so a replay runs whatever lym the host PATH holds."
    fix: "In D2, drop the claim 'so no bare `lym` from `PATH` ... runs' and say which `lym` the replayed hook commands reach: the edit-record hook (`editRecordHookCommand`, `lym shuttle <edit verb>`) and the batching-nudge hook (`batchingNudgeHookCommand`, `lym shuttle <batching verb>`) call bare `lym`, installed whenever `shuttle.edit_loop_edits` is above 0 in a non-interactive run and `claude.batching_nudge.enabled` is true (both are on in the templates). Recommended, within the record's Out scope line: D5's spawn runs `sh` with a `PATH` whose first entry is a directory holding only the `lymbin`-built `lym` the test hands the world. Add that to D5's exemption bound as what the spawn lets through: any `lym` verb those commands start, run from that binary. Alternatively, D3 adds the two commands to the `lym` path seam, which changes production hook text and must then be named in Scope. Add a `tier1` criterion that a replayed after-edit hook runs the world's `lym`, not one from the host PATH."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:105
    summary: "The runner names each run directory with a random id from crypto/rand that has no seam. The launch pointer, the settings path and every hook command's events path carry that directory, so the recorded launch can never match and no binding in D4 can know the value beforehand."
    fix: "Settle in D3 and D4 how the run directory reaches a binding. Either (a) add a run-id source to D3's seams, set through the same `shuttleengines` entry point or on the runner beside `shuttleengine.Runner.SetClock`, and filled by `llmrec` with the recording's placeholder value; or (b) state in D4 that `llmrec` binds a value minted during the replay on first sight, by its shape (as `tmuxrec` already does for inject buffers and pids), naming the run id as one such value. State the bound of whichever you pick: an unset run-id source keeps `newRunID` in `internal/shuttleengine/rundir.go`. The D1/D2/D4 criterion's 'bindings that differ from the recording's in every placeholder' then covers it."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:150
    summary: "The fixer-fixed scenario cannot serve the row it replaces. The queue's culprit gate passes only once fail.txt is deleted and committed, and D2 refuses to save a deletion or an index change. D6's turn makes no commit, so the real fixer judge reads a dirty tree and re-prompts or halts instead of landing."
    fix: "Make D6's `fixer-fixed` and D7 agree with the queue fixture and the real fixer. (1) In D6, have the turn edit the gate's file so the gate passes, commit that edit as one single-parent commit (D2's commit kind), and then write its report. A turn that leaves the tree dirty meets the fixer's dirty-tree re-prompt in `internal/landingshed/fixerrun.go`. (2) In D7, say that the rows built on `culprit` and `failingGate` in `internal/loomcli/finalize_queue_integration_test.go` take the scenario's gate file and broken content in place of `fail.txt` and `test ! -e fail.txt`. Name the bisect rows' gate as changing with them, and say what each of those rows still pins. Or keep `fail.txt` for the bisect rows and give only the culprit fixer row the scenario's fixture."
  - id: F4
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:93
    summary: "Recording against the operator's logged-in config directory has no stated bound. Every live session of the account writes registry entries, transcripts and history there during a tier3 run, and the directory holds credentials. The Constraint's stripping step then edits the recording after D6's replay check, which writes content into a recording against PATTERN-test-stand-ins."
    fix: "In D3 or D2, state which provider files the recorder takes and the bound: only files under the session's own transcript directory and registry entry, named by the recorded session id, plus a closed list of other paths. A path outside that list fails the save, naming it; credentials files and other sessions' files never enter a recording. In the Constraints, replace 'stripping anything secret' with: a recording that holds a secret is refused at save, naming the path, and is recorded again, never edited. Also state how the operator's config-dir path in the launch line's CLAUDE_CONFIG_DIR export is bound as a placeholder, so no home path lands in `testdata`."
  - id: F5
    severity: BLOCKING
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:123
    summary: "D4 and D7 have the world and the moved queue rows skip on an OS other than the recording's. PATTERN-test-speed's 'No test skips by design' allows only the tier selector's skip and a skip naming a missing prerequisite; a test bound to one OS sits in a file only that OS compiles, or its row is not generated."
    fix: "In D4 and D7, replace the run-time OS skip with the PATTERN-test-speed forms. A recording-backed test or row is not generated on another OS (the loop passes over it before `t.Run`), or it sits in a file whose name or build constraint compiles only on the recordings' OS. Say what the moved rows cover on other OSes afterwards. If none, say so in D7 as the bound of the move."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:56
    summary: "In a hub run the Stop recording and creel's turn-end delivery are one merged command, so a selection by command cannot run the events recording without creel's step. The D2/D5 criterion 'runs the events recording and never creel's commands' cannot hold as worded."
    fix: "In D2, say the replay runs the Stop command the run's settings.json holds whole: in a hub, `creelStopHookCommand` in `internal/shuttleengine/claudeengine/settings.go`. Add as the bound that its creel step calls `lym` only when the strand's mail flag file stands, and that a replay world never creates that flag. In D2's skip list, keep only the separate creel entries: the after-tool mail hook and the idle waiter. Reword the D2/D5 criterion to: a replayed Stop event appends its stamp and payload to the events file, and starts neither creel's mail verb nor its waiter."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:67
    summary: "Comparing the bound roots also picks up lym's own run directory under the anchor (.lym/shuttle/<run id> with events.jsonl, settings.json, edit records and the activity stamp) and git's writes for a commit. D2 is silent on both, and 'an index change' is undefined, so a commit can trip D2's own refusals or lym's files get replayed as agent writes."
    fix: "In D2, exclude from the root comparison the run's own directory under `.lym/` and the repository's git directory. The real hook commands and the committer write those in replay. Define the refused 'index change' as an index that differs from the worktree branch's HEAD tree when the session ends, so a commit's own index update is no refusal."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:66
    summary: "D2 finds worktree writes and commits by comparing the roots, but not when or how often. An end-state comparison gives one content per path and no position against the tmux calls. D4's rule that an effect fires at the call it preceded needs that position, as do the edit hook's content hash and a transcript the wait loop reads mid-turn."
    fix: "In D2, state when the recorder snapshots the bound roots and the provider files, for example at each tmux call and at each captured hook invocation. Say that each effect takes the offset and the following call of the snapshot that first shows it. State the bound: writes between two snapshots collapse into the last content, and a file written and then restored between snapshots leaves no effect."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:108
    summary: "D4 binds placeholders in hook payloads and provider files, but Claude Code files a transcript under an encoded form of the working directory, and the registry names its files by pid. tmuxrec's bindings replace only literal values, so these derived values are never bound."
    fix: "In D4, name the derived forms a binding covers, with the rule that derives each: the encoded project directory under the config directory's projects tree, as Claude Code derives it from the cwd; the registry file name and pid; and the transcript path in hook payloads. Record the encoding rule's evidence by Claude Code version, as a recorded path pair in the support log or a pin in the kit's `tier0` test. Or state that `llmrec` binds each derived form by its shape on first sight, as in F2's option (b)."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:115
    summary: "D4 says each sleep returns at once and advances the replay time, and that hook stamps and the runner share one time base. But the runner's send settle and pane probe sleep through the package var `inputSleep` (real time.Sleep, outside Clock), and transcript timestamps keep the recording day's wall time."
    fix: "In D4, either add the runner's input sleep to the replay clock through a field set with `shuttleengine.Runner.SetClock`, not the package var (PATTERN-test-speed: time is a field, never a package-level var), and name that seam in D3; or state as D4's bound that send settles and probe intervals sleep in real time during replay. Then say the time base covers hook stamps only, and that transcript timestamps stay as recorded, which the interrupt reader reads only when a turn was interrupted."
  - id: F11
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:92
    summary: "D3's seams live in the test process, but the replayed hook commands and the lym they start run in child processes that read HOME, CLAUDE_CONFIG_DIR and PATH from their environment. D3's bound that the stamp-time variable moves only its own session's times is false, since no engine scrub names the variable and reed's server passes its environment to every pane."
    fix: "In D3 and D5, state the environment D5's spawn hands `sh`: HOME and CLAUDE_CONFIG_DIR set to the world's config tree, the stamp-time variable, and the PATH of F1. Restate the stamp-time bound as what it lets through: any process on a reed server whose environment carries the variable stamps that server's sessions' events, which feed the wait loop's time terms and the edit-loop watch. Bound it, for example by adding the variable to the Claude engine's scrub (`claudeengine.ScrubbedEnv`) so reed's server never inherits it, with the replay's own spawn setting it directly."
  - id: F12
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:134
    summary: "D5's tier0 test reads events from the recorded hook payloads without spawning. The events reader parses lym's own stamp-and-payload lines, which only the hook commands write, so the tier0 test would write lym's events format by hand, which D2's rationale and the rejected alternative bar."
    fix: "In D5, say what the `tier0` events reading runs over. Either the recording stores the events file the real hook commands wrote during the `tier3` run, with the bound that this file is lym's own output, refreshed only by recording again. Or the `tier0` test runs only the payload readers (the hook payload fields the engine parses) over the recorded payloads, and the events-file reading stays in the `tier1` replay test. Fix the D5 criterion to match."
  - id: F13
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:180
    summary: "Landingshed's fix review also runs a session on FixerSeats, which today's default spentFixerSeats answers. D6 records no fix-review scenario, so under D7's new default (the world with no recording) a row that reaches the fix review fails on an unanswered call instead of pinning its stop."
    fix: "In D7, say which rows reach the fix-review session (`internal/landingshed/fixreview.go`, through `deps.FixerSeats.Run`), such as `ARunWithAFixerChangeLeadsNoBatch`, and how each is answered. Either add a fix-review scenario to D6, recorded in `internal/landingshed`, or keep those rows off the session by a config that skips the fix review, and say which. Add the answer to the D7 criterion."
  - id: F14
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:177
    summary: "Today's spentFixerSeats leaves no report, so those rows pin the fixer's no-report end. D6's fixer-spent writes a report and reaches the spent end instead. D7 also keeps a passing wrapper only for finalizingSeats, so the rows' fixer-run counts and the state they read at the fixer's turn (onRun) lose their seam."
    fix: "In D7, state that the `spentFixerSeats` rows keep a passing wrapper over the real seats that counts runs and runs the row's hook at the turn, as `finalizingSeats` does. State which fixer end each row pins after the move. If the no-report end loses its only queue-level row, either add a no-report scenario to D6 or say which test outside the queue file pins that end."
  - id: F15
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:109
    summary: "D4 makes the launch-shaping config the scenario's, set through configengine, but the queue rows set landingshed deps in Go: Fixer is claude:test-model, which mismatches the recorded launch line, and FixerTimeoutMin is 1, which ends a replay whose recorded offsets pass sixty seconds as a timeout on the replay clock."
    fix: "In D7, say that the moved rows take the scenario's model choice and fixer turn limit from the kit's scenario definition in place of `deps.Config.Fixer` and `deps.Config.FixerTimeoutMin`, and that D6's scenario definition fixes the turn limit the recording ran under. Or state in D4 that the replay clock's deadline terms read the recording's offsets against the row's limit, and name the rows' limit as part of the scenario config."
  - id: F16
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:192
    summary: "The PATTERN change drops 'the one module' from PATTERN-test-stand-ins' overview, but D8 edits only the background's LLM-session section. The background's general rule still says the stand-in sits 'below the one module that reaches it in production' and that a stand-in is 'kept in the one package that reaches the thing', so the background and the new overview line disagree."
    fix: "In D8, add that the `pattern/PATTERN-test-stand-ins.md` section 'Something outside the repository' changes with the overview line. Its first bullet's 'below the one module that reaches it in production' becomes 'below the modules that reach it', and its second bullet's 'kept in the one package that reaches the thing' admits a boundary that two modules reach, such as reed and the provider engine for an LLM session."
  - id: F17
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:239
    summary: "The record leaves facts its scenarios rest on to be found out later. Open risks says the fixture data 'must fit' both the issuing module and the queue hub. D6 never says what fabric the mergeresolve tier3 test merges through, and mergeresolve's tests have only a fake merge surface. D5's kit tier1 replay never says where it gets the issuing modules' specs without hand-writing them."
    fix: "Do the research now and record it. In D6, name the merge surface the `internal/mergeresolve` `tier3` test drives: a real `fabricengine.Fabric` over a `hubforge` hub, which `internal/landingshed`'s tests already import, never a new fake, since PATTERN-test-stand-ins bars a new stand-in for fabric. Check that the queue hub can build each scenario's conflict and gate (see F3), and record the result in place of the third Open risks line. In D5, say how the kit's `tier1` replay builds each scenario's spec: from the issuing module's real code, or by moving that replay into the issuing modules' own `tier1` tests."
  - id: F18
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:233
    summary: "The peer run fabric-core-merge-landing, halted at Code-Bouncer, has changed internal/mergeresolve/mergeresolve.go, its test, internal/loomcli/landingdeps.go and docs/research/no-fake-other-modules.md. This task drives the real mergeresolve.Resolver.Resolve in D6 and D7 and edits that doc in D8. The record and the support log's peer read never name that run."
    fix: "For the parent: decide whether this task lands after `fabric-core-merge-landing` and builds on its mergeresolve and merge-surface changes, or proceeds now and leaves the rebase to whichever lands second. The writer then names the peer and the order in Open risks, or in D6 and D8 when the order is settled."
  - id: F19
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:235
    summary: "D6 and D7 rest on three billed tier3 recordings that only the operator may run. The record leaves that approval to mid-run (Open risks: a declined or failed recording leaves D7 unmet), so the run may reach its D7 cards with no recording and no settled way forward."
    fix: "For the parent: confirm before Plan that the operator will run the three `tier3` recording tests when the run asks, or rule the fallback, for example that the task lands the kit, the seams and the contract tests and leaves D7's row move to a board note. The writer then records the answer in Open risks or D7."
  - id: F20
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:89
    summary: "D3 says a recorded launch is the one production sends, but the recording world sets the capture step, which changes the settings.json hook commands. The recorded session ran under settings that neither production nor replay writes."
    fix: "In D3, state the bound: the capture step adds one hook command per event while recording, so the recorded session's settings differ from production's by that command alone. The tmux calls the recording matches carry no settings content."
---

The record designs the stand-in at the right boundary, and the PATTERN fit is sound in outline.
Four of its mechanisms fail against the code as it stands:
- The replayed hooks reach a bare `lym` (F1).
- The random run directory defeats matching (F2).
- The fixer-fixed scenario cannot serve its row (F3).
- Recording against the operator's live config directory has no bound (F4).

### [BLOCKING] Replayed hook verbs run a bare lym from PATH

**Location:** `_lym/discussion/decision-record.md:58` (D2), with D3 and D5.

**Issue:** `editRecordHookCommand` (`internal/shuttleengine/claudeengine/editrecord.go:27`) and `batchingNudgeHookCommand` (`batchingnudge.go:99`) render `lym shuttle …` with no path.
`buildSettings` installs both by default (`settings.go:583-597`; `claudeengine/template.yaml:11`, `shuttleengine/template.yaml:15`).
`LymBinary` feeds only the python guard and the status line (`claudeengine.go:243`, `settings.go:266`, `settings.go:369`).
D2's "no bare `lym` from `PATH`" claim is false, and D5's `sh`-only bound lets through whatever `lym` the host's PATH holds.

### [BLOCKING] The runner's random run id defeats the recorded launch match

**Location:** `_lym/discussion/decision-record.md:105` (D4), with D3.

**Issue:** `newRunID` draws from `crypto/rand` (`internal/shuttleengine/rundir.go:56-63`), and `runDirRoot` places the run directory under `.lym/shuttle`.
The launch pointer and the settings and events paths all sit in that directory (`claudeengine.go:219-316`).
`tmuxrec`'s bindings are a fixed map given to `NewReplay` (`tmuxrec.go:205-269`).
D3 seams only the engine's session id.

### [BLOCKING] fixer-fixed cannot serve the culprit fixer row

**Location:** `_lym/discussion/decision-record.md:150` (D6), with D2 and D7.

**Issue:** The culprit gate ends `test ! -e fail.txt` (`internal/loomcli/finalize_queue_integration_test.go:1731`), and the row's fix is `git rm` plus a commit (`:1849-1856`).
D2 refuses deletions and index changes.
D6's turn makes no commit, and the fixer's judgment of a dirty tree re-prompts or halts (`internal/landingshed/fixerrun.go:58-59, 300`).

### [BLOCKING] Recording against the operator's live config directory is unbounded

**Location:** `_lym/discussion/decision-record.md:93` (D3), with D2 and the Constraints at line 221.

**Issue:** The registry and the transcripts in that directory are shared by every live session (`claudeengine/resume.go:303-326`).
The record names no rule that keeps other sessions' files and credentials out of `testdata`.
Stripping by hand after D6's replay check commits an unreplayed recording, and writes content into it, which PATTERN-test-stand-ins bars.

### [BLOCKING] The OS skip departs from PATTERN-test-speed

**Location:** `_lym/discussion/decision-record.md:123` (D4) and line 184 (D7).

**Issue:** `pattern/PATTERN-test-speed.md`'s "No test skips by design" admits only the tier selector's skip and a skip that names a missing prerequisite.
A test or row bound to one OS sits in that OS's file, or its row is not generated on another OS.

### [MEDIUM] The Stop hook is one merged creel command in a hub

**Location:** `_lym/discussion/decision-record.md:56` (D2), and the criterion at line 249.

**Issue:** With a board directory told (`claudeengine.go:362-377`), `buildSettings` replaces the Stop recording with `creelStopHookCommand` (`settings.go:135-141, 598-605`).

### [MEDIUM] The root comparison sweeps up lym's run directory and git's writes

**Location:** `_lym/discussion/decision-record.md:67` (D2).

**Issue:** `NewRunner` sets the pane cwd to the anchor, and `runDirRoot` puts the run directory under the anchor's `.lym` (`internal/shuttleengine/run.go:171-183`, `rundir.go`).
"An index change" has no definition that excludes a commit's own index update.

### [MEDIUM] Effects found by comparing roots carry no position

**Location:** `_lym/discussion/decision-record.md:66` (D2), with D4.

**Issue:** D4's firing rule needs each effect's preceding call.
The edit hook hashes content at hook time (`editrecord.go:30-38`).
The wait loop reads transcript progress mid-turn (`send.go:503`, `prober.go:129`).

### [MEDIUM] Derived values in payloads and provider files are not bindable

**Location:** `_lym/discussion/decision-record.md:108` (D4).

**Issue:** Claude Code's encoded project directory and the registry's pid file names are derived from bound values, and `Bindings.placehold` replaces literals only (`tmuxrec.go:209-232`).

### [MEDIUM] Some runner sleeps bypass the replay clock

**Location:** `_lym/discussion/decision-record.md:115` (D4).

**Issue:** `inputSleep` is a package-level `time.Sleep` (`internal/shuttleengine/run.go:1589-1590`) used at `run.go:1614` and `run.go:1711`.
Transcript timestamps stay on the recording's wall time (`prober.go:166`, `sessionread.go:183`).

### [MEDIUM] The seams do not reach the spawned hook processes

**Location:** `_lym/discussion/decision-record.md:92` (D3), and the stamp-time bound at line 97.

**Issue:** The hook-side `lym` resolves HOME and CLAUDE_CONFIG_DIR from its environment (`audit.go:141-147`, `scope.go:139-148`).
The stamp-time variable is in no engine scrub, so reed's server hands it to every pane (`pattern/PATTERN-test-isolation.md`, "Hermetic servers"; `shuttleengines.go` `claudeScrub`).

### [MEDIUM] The tier0 events reading would write lym's events format by hand

**Location:** `_lym/discussion/decision-record.md:134` (D5).

**Issue:** The events file is lym's stamp-and-payload output of `recordingCommand` (`settings.go:477-481`).
A `tier0` test cannot run the hooks that write it.

### [MEDIUM] The fix-review session is answered by no scenario

**Location:** `_lym/discussion/decision-record.md:180` (D7), with D6.

**Issue:** `internal/landingshed/fixreview.go:225` runs the fix review through `deps.FixerSeats.Run`, which the default `spentFixerSeats` answers today (`finalize_queue_integration_test.go:91`).

### [MEDIUM] The spent rows lose their no-report path and their turn hooks

**Location:** `_lym/discussion/decision-record.md:177` (D7).

**Issue:** `spentFixerSeats` leaves no report (`finalize_queue_integration_test.go:198-210`), so the rows reach the no-report end (`fixerrun.go:57`), while `fixer-spent` reaches the spent end (`fixerrun.go:52`).
The rows read `seats.runs` and `onRun` (`:404-425`, `:1783`, `:1869-1876`).

### [MEDIUM] The rows' Go-set fixer config does not match the scenario config

**Location:** `_lym/discussion/decision-record.md:109` (D4), with D7.

**Issue:** `deps.Config.Fixer = "claude:test-model"` and `FixerTimeoutMin = 1` (`finalize_queue_integration_test.go:84-85`).
The fixer table's timeout is the turn limit times the turns left (`fixerrun.go:120, 154`).

### [MEDIUM] D8 leaves the stand-ins background's general rule on "the one module"

**Location:** `_lym/discussion/decision-record.md:192` (D8).

**Issue:** `pattern/PATTERN-test-stand-ins.md:51-55` keeps "below the one module that reaches it in production" and "kept in the one package that reaches the thing".
The PATTERN changes line at decision-record line 272 drops "one".

### [MEDIUM] The scenario fixtures and the kit replay's spec source are deferred

**Location:** `_lym/discussion/decision-record.md:239` (Open risks), with D5 and D6.

**Issue:** `internal/mergeresolve/mergeresolve_test.go` builds its deps over `fakeMergeSurface` and `shedfake.MergeShuttle` (`:110-127`).
D6 names no merge surface for the `tier3` recording test.
The fixer and resolver specs are built inside `landingshed` and `mergeresolve`, and D5 does not say how the kit's `tier1` replay obtains them.

### [MEDIUM] A peer run changes the resolver and the inventory doc

**Location:** `_lym/discussion/decision-record.md:233` (Open risks).

**Issue:** `lym loom peers` lists `fabric-core-merge-landing` (halted · Code-Bouncer) with changes to `internal/mergeresolve/mergeresolve.go`, `internal/mergeresolve/mergeresolve_test.go`, `internal/loomcli/landingdeps.go` and `docs/research/no-fake-other-modules.md`.
The support log's Turn 1 names only two other entries.

### [MEDIUM] D7 rests on an operator approval left to mid-run

**Location:** `_lym/discussion/decision-record.md:235` (Open risks).

**Issue:** PATTERN-test-stand-ins makes running `tier3` the operator's call.
The record states that a declined recording leaves D7 unmet, and rules no fallback.

### [LOW] The capture step changes the recorded settings

**Location:** `_lym/discussion/decision-record.md:89` (D3).

**Issue:** The recording world's capture step adds hook commands, so the recorded session's settings are not production's.

## Rejected

- existing-paths 9 (the process seam names only liveness and start time, not the resume and holder readers): an enumeration of callers, which the rubric's "Do not flag" list leaves to Plan; D3 already seams "its reads of the provider process" as a whole.
- interactions "D8 × PATTERN changes: held": not a finding; the handler's F16 raises the background gap that pair check missed.

## Focus departures

- "D3, D2, D5 against the current code … and by shuttleengine, seatengine, mergeresolve and reed outside the Claude engine": reed's own process, clock and sleep reads beyond its `reedengine.Outside` fields were not traced this round. The runner's were traced (F2, F10), and seatengine and mergeresolve reach the provider only through the runner. The gap is reed's internal waits during a replayed boot.
