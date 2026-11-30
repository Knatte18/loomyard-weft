---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/09-llmrec-world.md:80
    summary: "The recording world puts the Claude engine behind a wrapper that passes every call on. A kit that imports no concrete engine can only wrap the `shuttleengine.Engine` interface, and that hides every optional interface the runner type-asserts. So the recorded live session runs a different send, readiness and signal path from both production and the replay world."
    fix: "In card 9, drop the wrapper sentence. The recording world's engine set is the one `shuttleengines.NewForWorktreeWithSeams` returns, unchanged, so the runner sees `*claudeengine.Claude` and its optional interfaces. In card 11, take `Readings.Startup` from `Engine.Startup` over each recorded `capture-pane` answer, through the engine `EngineSet.Lookup(\"claude\")` returns, instead of from the answers the live runner asked for. In card 10, change the sentence saying the stored startup classification is the one the live runner made, so it names that reading instead. The tier0 test then stays a drift check for every later engine change."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:guard-reach
    location: _lym/plan/11-conflict-resolved-scenario.md:46
    summary: "No card says when `Recorder.End` takes its final snapshot. After a done session, `Resolver.Resolve` itself stages and concludes the merge, making a two-parent commit and changing the index. A final snapshot after `Resolve` returns trips card 8's two-parent, commit-while-merging and index-change refusals, so no `conflict-resolved` take can be saved."
    fix: "In card 11, state that the recording world's runner is wrapped as the resolver's `Shuttle`, a wrapper that passes `EngineName` and `Run` to the runner and calls `Recorder.End` as soon as `Run` returns, before `Resolve` stages or concludes. State also that the assertion that the session neither staged nor committed reads the recording's effects and the `Check` result, not the worktree after `Resolve`. In card 8, add to `End`'s bullet that the recorder takes its final snapshot when the session's run ends, never after the issuing module acts on the worktree."
  - id: F3
    severity: BLOCKING
    class: scope
    origin: lens:repo-invariants
    location: _lym/plan/07-llmrec-recording-format.md:4
    summary: "Card 7 starts the test package `internal/testkit/llmrec`, but no card creates its `TestMain` calling `tmuxkit.Main`. `cmd/lym/tmuxisolation_test.go` and `PATTERN-test-isolation` require one in every test package."
    fix: "In card 7, add `internal/testkit/llmrec/testmain_test.go` to the Create list after `internal/testkit/llmrec/doc.go`. After the line `It adds about 0.1 seconds to one tier0 run.`, add the Intent line: `testmain_test.go` is a support file, `untagged`, whose `TestMain` runs the package tests through `tmuxkit.Main`. Checked together with F4's fix through `lym loom validate-plan --overlay`, which reports no blocking finding."
  - id: F4
    severity: BLOCKING
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/09-llmrec-world.md:24
    summary: "The world asserts: it fails the test at cleanup naming each unanswered call, and fails a failed hook spawn with `t.Errorf`. `PATTERN-test-isolation` says a kit asserts nothing beyond `t.Fatalf` on its own setup, with two named exceptions. Card 9 lists the pattern file only under Extends, which cannot rewrite that sentence."
    fix: "In card 9, move `pattern/PATTERN-test-isolation.md` from `**Extends:**` to `**Edit:**`, removing the Extends group. In its Intent, add that the Testkit Enforcement sentence naming two exceptions is rewritten to name a third, `llmrec`'s world, which fails a test at cleanup for each unanswered call and with `t.Errorf` for each failed or overrunning hook spawn. Checked together with F3's fix through `lym loom validate-plan --overlay`, which reports no blocking finding."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/10-llmrec-readers.md:19
    summary: "Card 10 computes the signal readings with unnamed hook payload readers over every captured hook effect. Card 11 stores them from `ParseSessionSignals` over the live events file. Card 4's capture step captures every event key, PostToolUse and PreToolUse included, while the events file holds only the events the recording commands write. The equality card 11 asserts on a fresh take, and card 10 pins in tier0, compares two different readings."
    fix: "In card 10, name the reader. `ReadRecording` builds the events-file lines from the hook effects of the events whose settings entry runs the recording command (a stamp line in `recordingCommand`'s shape at the effect's offset, then the bound payload), and reads them with the engine's `ParseSessionSignals`. In card 7, make `Readings.Signals` say it holds that parser's signal kinds. Card 11 already fills it from `ParseSessionSignals` over the live events file, so the two cards then name one reading."
  - id: F6
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/plan/05-shuttleengines-caller-seams.md:42
    summary: "D2 says replay runs every command the run's `settings.json` declares for an event, save creel's separate entries. Card 5's `ReplayHookCommands` also filters entries by matcher, reading each tool matcher as an anchored regular expression, as Claude Code reads it. Neither the plan nor the decision record grounds that claim about Claude Code. The filter is scope the answer key does not license, and it rests on an outside fact nobody researched."
    fix: "Choose one: (a) drop the matcher filter from card 5's `ReplayHookCommands` and its `Read`-payload row, so replay runs every declared command of the event as D2 states; or (b) keep the filter, and have the parent record an added entry with `lym loom decision add`. The entry states the matcher rule and its source in Claude Code's hook documentation, including whether a tool matcher is anchored, and card 5 cites it."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/09-llmrec-world.md:54
    summary: "Card 9 keeps D3's bound that the world sets no notifier, so the edit-loop watch returns before it reads the edit records and replay leaves it untested. The parent's added entry, Edit-record stamps join the stamp-time seam, chose option (a) so the one time base covers the edit-loop watch, and the Goal marks D3's edit-record bound superseded. Neither card 9 nor the overview carries that."
    fix: "Choose one: (a) in card 9, the world sets a notifier through `Runner.SetNotifier` that records each line it is handed, exposes them through a `World` accessor, and drops the untested-watch bound; or (b) the parent records with `lym loom decision add` that the watch stays untested in replay despite the added entry, and the overview's `added entries win` decision names it."
  - id: F8
    severity: LOW
    class: design
    origin: lens:guard-reach
    location: _lym/plan/08-llmrec-recorder.md:39
    summary: "`Begin` finds the run directory as the one new directory under the run-dir root. `Resolver.Resolve` can run a second conflict attempt, which calls `SessionIDSource` again. That runs `Begin` a second time over two new directories, a state no card defines and no row reaches."
    fix: "In card 8, state that `Begin` on a recorder already begun fails, naming the second session id. Recording a second session is outside the kit, and the take is recorded again. Add that row to `TestRecorder_Check`."
  - id: F9
    severity: LOW
    class: scope
    origin: lens:guard-reach
    location: _lym/plan/08-llmrec-recorder.md:65
    summary: "No `TestRecorder_Check` row reaches two of the secret refusal's sources: `CLAUDE_CONFIG_DIR` naming no bound directory, and the closed list of Claude Code account variables."
    fix: "In card 8's `TestRecorder_Check` refusing rows, add a row in which `ANTHROPIC_API_KEY` is set in the `RecorderOptions` environment and its value appears in a tmux answer. Add one in which `CLAUDE_CONFIG_DIR` names a directory outside the bound ones and its value appears in a hook payload. Each asserts that the error names the call or effect and not the value."
  - id: F10
    severity: LOW
    class: scope
    origin: lens:guard-reach
    location: _lym/plan/05-shuttleengines-caller-seams.md:57
    summary: "`ReplayHookCommands` prescribes a `SessionStart` matcher branch over the payload's `source`, and no row of `TestNewForWorktreeWithSeams` reaches it. The split entries exist only when a compaction context is set."
    fix: "In card 5's `TestNewForWorktreeWithSeams`, add a row over settings prepared with a non-empty compaction context. A `SessionStart` payload with `source` `startup` returns the recording command of the non-compaction entry alone, and one with `compact` returns that entry's recording command and the compaction command."
  - id: F11
    severity: LOW
    class: scope
    origin: handler
    location: _lym/plan/12-conflict-resolved-replay.md:28
    summary: "Card 12 widens the tier0 test `TestRecordings_ReadersMatchTheStoredReadings`: it adds a floor, and its recording gives the loop its first case. Yet it states no estimate of the seconds that adds, and the overview's budget line counts cards 2 to 10 only."
    fix: "In card 12, after the floor sentence, add that the recording and the floor add about 0.5 seconds to one tier0 run, the per-recording figure card 10 gives. In the overview's tier0 budget decision, name cards 2 to 10 and 12."
---

### [BLOCKING] The recording world's engine wrapper hides the Claude engine's optional interfaces

**Location:** `_lym/plan/09-llmrec-world.md:80`

**Issue:** The runner reads most of its behaviour through type assertions on the `Engine` it holds:
`SessionCycler` (`internal/shuttleengine/send.go:192`), `InputBoxReader` and `StyledBoxReader` (`readiness.go:75`, `:84`), `SessionSignalParser` (`activity.go:255`, `send.go:449`), `InterruptGuard` (`interruptguard.go:34`), and others.
`internal/shuttleengine` declares 44 interface types.
`llmrec` may not import `claudeengine`, so its wrapper can only embed or hold the `shuttleengine.Engine` interface.
Such a wrapper exposes `Engine`'s methods alone.
The live runner would then drive the session without signal parsing, input-box reading or session cycling.
The recorded session would differ from production, and the tmux calls it records would differ from those the unwrapped replay world makes.
`shuttleengines.NewForWorktreeWithSeams` returns an `EngineSet`, which only `EngineSet.Lookup` and `shuttleengine.NewEngineSet` would let the kit rebuild around a wrapper; neither keeps the concrete type.
`PATTERN-test-stand-ins` admits a pass-through wrapper, but this one does not pass everything through.

### [BLOCKING] The recorder's final snapshot meets lym's own merge conclusion

**Location:** `_lym/plan/11-conflict-resolved-scenario.md:46`

**Issue:** `resolveConflicts` runs `Shuttle.Run` (`internal/mergeresolve/mergeresolve.go:101`).
On a done session with a clean marker scan, it calls `MergeStageResolved`, `MergeStageTracked` and `MergeContinue` (`:135–141`).
Card 8 refuses a commit while a merge was in progress at `Begin`, a commit with two parents, and an index that differs from both its start and the HEAD tree.
Card 11 runs `Resolve` over the recording world and asserts a resolved outcome, but it never says when `End` runs.
If `End` runs after `Resolve`, every take is refused.

### [BLOCKING] The llmrec test package has no TestMain

**Location:** `_lym/plan/07-llmrec-recording-format.md:4`

**Issue:** `PATTERN-test-isolation` requires every test package to run its tests through `tmuxkit.Main`, enforced by `cmd/lym/tmuxisolation_test.go`.
Cards 7, 8, 9 and 10 add internal and external test files to `internal/testkit/llmrec`, and no card creates its `testmain_test.go`.
The sibling kit `internal/testkit/tmuxrec` has one.
A kit's test file may import `tmuxkit`, since `kitDeniedImports` binds non-test files only.

### [BLOCKING] The world asserts, against the testkit rule, and the pattern file sits under Extends

**Location:** `_lym/plan/09-llmrec-world.md:24`

**Issue:** `pattern/PATTERN-test-isolation.md:208–211` says a kit asserts nothing beyond `t.Fatalf` on its own setup, naming two exceptions, `shedfake` and `envelope`.
Card 9's world fails the test at cleanup for unanswered calls, as D4 decides, and fails failed hook spawns with `t.Errorf`.
The decision record asks for that failure, and the constraint wins where the two conflict.
The card can meet both only by naming the world as an exception in the pattern file, and that rewrite needs `**Edit:**`, not `**Extends:**`.

### [MEDIUM] Cards 10 and 11 name two different signal readings as one

**Location:** `_lym/plan/10-llmrec-readers.md:19`

**Issue:** Card 7's `Readings.Signals` is "the event kinds the hook payload readers read".
Card 10 computes it with "the hook payload readers over each hook effect's payload", naming no function.
Card 11 stores it from `ParseSessionSignals` over the live events file (`internal/shuttleengine/claudeengine/signals.go:85`).
That parser reads stamp and payload line pairs of the events the recording commands write (`settings.go:477`, `:536–553`).
Card 4's capture step adds a capture to every event key, so hook effects include `PostToolUse` and `PreToolUse` payloads that the events file never holds.
Card 11's assertion that `ReadRecording` equals the stored readings therefore compares different inputs.

### [MEDIUM] Matcher filtering in ReplayHookCommands goes past D2 and rests on an unverified claim about Claude Code

**Location:** `_lym/plan/05-shuttleengines-caller-seams.md:42`

**Issue:** D2 says replay runs every command the settings declare for the event, save creel's after-tool mail hook and its idle waiter.
Card 5 adds a matcher filter and states Claude Code's matcher semantics, an anchored regular expression over `tool_name`.
Neither the plan nor the decision record grounds that statement.
The edit-record matcher is `Edit|Write` (`editrecord.go:21`), and the batching matcher is a six-tool alternation (`batchingnudge.go:91`).
Anchoring decides which payloads run these hooks, so a wrong reading makes replay run a different hook set from the one the live session ran.

### [MEDIUM] Card 9 keeps the edit-loop bound the added entry superseded

**Location:** `_lym/plan/09-llmrec-world.md:54`

**Issue:** The added entry Edit-record stamps join the stamp-time seam took option (a), whose rationale is that option (b) leaves the edit-loop watch untested over replay.
The Goal says D3's and D4's edit-record bounds are superseded.
Card 9 still sets no notifier and states that replay leaves the watch untested.
The stamp change card 4 makes is then never exercised by a replay.

### [LOW] A second conflict attempt runs Begin twice

**Location:** `_lym/plan/08-llmrec-recorder.md:39`

**Issue:** `resolveConflicts` loops up to `maxConflictAttempts` (`mergeresolve.go:95`), building a new spec and calling `Shuttle.Run` again when markers remain.
The second launch calls `SessionIDSource`, so `Begin` runs again, and the run-dir root then holds two directories that were not there at `NewRecorder`.
Card 8 defines neither outcome.

### [LOW] Two secret sources have no reaching row

**Location:** `_lym/plan/08-llmrec-recorder.md:65`

**Issue:** The secret refusal names `CLAUDE_CONFIG_DIR` naming no bound directory, the env module's variables and a closed account-variable list.
The rows reach only credentials values and an env-module variable.

### [LOW] The SessionStart matcher branch has no row

**Location:** `_lym/plan/05-shuttleengines-caller-seams.md:57`

**Issue:** `buildSettings` splits `SessionStart` into `startup|resume|clear` and `compact` entries when a compaction context is set (`settings.go:78–82`, `:560–564`).
Card 5 prescribes the source match, and no row of its test reaches it.

### [LOW] Card 12 states no tier0 estimate

**Location:** `_lym/plan/12-conflict-resolved-replay.md:28`

**Issue:** Card 12 adds the reader test's floor and its first recording, which widens a `tier0` test.
It states no seconds.
The overview's budget names cards 2 to 10 alone.
The total, about 3.2 seconds, stays far inside the 60-second budget.

## Rejected

- Production exports only `llmrec` calls (`shuttleengines.NewForWorktreeWithSeams`, `ProjectDir`, `ReplayHookCommands`, `HookStampTimeEnv`, `Runner.SetRunIDSource`) as dead code under `PATTERN-test-only-code`: rejected, since that guard roots every function of a test-support package, so a function `internal/testkit/llmrec` calls counts as reached (`pattern/PATTERN-test-only-code.md:26`).
- Card 9's spawn environment passing `TMPDIR`, `TMUX_TMPDIR`, `GIT_CEILING_DIRECTORIES` and `XDG_STATE_HOME` beyond D5's list, as unlicensed scope: rejected, since `PATTERN-test-isolation` asks a subprocess environment built from scratch to pass `TMUX_TMPDIR` through, and the rest keep the spawn inside `tmuxkit.Main`'s isolation, which the constraints license.
- `TestNoRecordingWorld_FailsTheFirstCallNamingIt` spawning in `tier0`: rejected, since reed's session spawn goes through the told Outside's tmux when one is set (`reedengine/lifecycle.go:476–488`), and the watchdog spawn sits in `reedcli` alone.
- Card 3's search missing a reader: rejected, since every enclosing function of `claudeHomeDir()`, `LoadConfig(`, `loadConfigOrRefuse(`, `proc.IsAlive`, `newSessionID()` and `os.Getenv(claudeConfigDirEnv)` in the engine is a card 3 target or is excluded with a stated reason.

## Focus departures

- "Card 9, replay clock and 'never hangs': follow the wait loop, `Runner.Start`, reed's waits and locks and any file watch or timer on that path": I checked the runner's own time reads, and it reads real time only through `realClock` and at `activity.go:95` and `run.go:777`. I did not trace reed's lock waits or `activity.go:95`'s relaunch bound against the replay clock.
- "Cards 7, 8, 9, 11 and 12, placeholders: list every value D3 and D4 name and every host-specific value a recorded session can carry": not driven value by value. Card 7 names a placeholder for each value D4 lists, and I did not check the order of overlapping paths or the JSON-escaped forms on both sides.
- "Card 8, recorder refusals and snapshots: check ... the git facts it relies on": the merge-conclusion interaction was driven (F2), and `Begin`'s timing was checked against `Runner.launch` (`createRunDir` before `Prepare`, `run.go:714–719`). I did not check the git facts of a pair worktree's git directories in a throwaway repository.
