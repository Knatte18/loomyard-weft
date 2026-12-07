---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/reedcli/barpush.go#runBarPush
    summary: The push cache keys a session's pushed fields by name and never forgets them while the name stays in the roster, so a session or server recreated under the same name never gets @lym_slack_state, @lym_autonomy_state or @lym_sync_status set.
    fix: "In internal/reedcli/barpush.go, make runBarPush forget what it pushed whenever a session may have been booted afresh. (1) Open the watch on both signal names: `pusher.open(fabriclayout.HubScratchDir(hub), reedengine.BarSignalFileName, reedengine.DiscoverSignalFileName)`. In the events case, when `event.Name == reedengine.DiscoverSignalFileName`, set `pushed = nil` before resetting the timer to the floor as a bar signal does. Every cold session boot writes that file once the session exists (`touchDiscoverSignal`, internal/reedengine/lifecycle.go:571), so a recreated session or a rebooted server gets every field at the next run. (2) Give barRoster a per-session entry count that `enter` bumps, return it from `snapshot` beside the orch directory, and have runBarPush delete from its pushed state, before calling push, every session whose count differs from the count at its last run. That covers a leave and a re-enter between two wakes. Add rows to TestRunBarPush_PushesOnItsCadenceAndAtOnceOnASignal in internal/reedcli/barpush_test.go: a discover-signal event makes the next push call record `knew: false`, and a leave and re-enter of one session between two wakes makes the next push hold no prior state for that session. Unverified: that the stop marker's atomic rename onto the discover signal file, which also wakes this watch, costs only one extra full push."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/reedengine/buttonrow.go#composeButtonRowLocked
    summary: A prime or beam session with no action-row buttons now draws the slack and autonomy toggles, but their click lines change into @lym_button_dir and @lym_orch_dir, which pinButtonRowLocked leaves empty when the row has no entries, so the clicks run outside the worktree and fail.
    fix: "In internal/reedengine/buttonrow.go, compute orchDir in composeButtonRowLocked before the `len(entries) == 0` return, so that return gives the orch directory for a prime or beam place. In pinButtonRowLocked, set orchDirWord to `sh.Quote(orchDir)` whenever orchDir is not empty, even with no entries. Then the autonomy click line (`panebin.go:299`) changes into the anchor. For the Slack toggle click, whose line changes into #{@lym_button_dir} (`panebin.go:247`): when the row has no entries and orchDir is set, set dirWord to the same quoted anchor. Check that the RC button, which is drawn only while @lym_button_dir is set, then behaves as wanted in such a session; that behaviour is unverified. The alternative is to keep the old rule: enterSession gives a session an orch only when its row renders entries, which needs an Engine method reporting that. Pick one and name it in the change description."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/reedcli/barpush.go#barRoster
    summary: A session the discovery loop enters joins the roster without waking the push, so a fresh prime or beam session shows no slack or autonomy toggle, and away unlit, for up to barPushCeiling (30 s) after it is entered, where the jobs drew within a redraw.
    fix: "In internal/reedcli/barpush.go, give barRoster a `entered chan struct{}` of capacity 1, made in newBarRoster. Have `enter` send on it without blocking (`select { case r.entered <- struct{}{}: default: }`). Have runBarPush select on `roster.entered` with the same body as a bar signal event: `cadence = pusher.timing.Base` and `timer.Reset(max(pusher.timing.Floor-pusher.now().Sub(lastRun), 0))`. Add a row to TestRunBarPush_PushesOnItsCadenceAndAtOnceOnASignal that enters a session during a backed-off wait and expects a push holding it within the floor."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-tests
    location: internal/reedcli/barpush.go#autonomyToggleWords
    summary: The diff drops the wantWord assertions of TestAutonomyToggle that pinned each beam.autonomy level's toggle word, moves the map to reedcli.autonomyToggleWords, and no test now pins it; no commit carries a Loosened-Check trailer.
    fix: "Add a tier0 table test in internal/reedcli/barpush_test.go (package reedcli), `tiergate.Require(t, 0)` and `t.Parallel()`, whose rows are the levels dobbyengine.AutonomyOff, AutonomyHalts and AutonomyFull with the literal words \"autonomy-off\", \"autonomy-halts\" and \"autonomy-full\", asserting `autonomyToggleWords[tt.level] == tt.want`. Unverified: that the test fails once the map is broken, which follows from the literal expected values."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: "The board entry names `lym claude statusline` (and `lym gate status`) among the processes a refresh starts, asks for every bar to be pushed and for the watchdog to read run state from the dobby's and creel's records, but the writer left Claude Code's status line polled on their own call with no ruling or added entry."
    fix: Leave the code in place and defer this finding to the run's parent. Its only sound change is the parent's ruling on the narrowing, either accepting it with a board note for a new task that pushes Claude Code's status line and reads run state from the dobby's and creel's records, or asking this run to build it.
  - id: F6
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: The board entry asks to report the load before and after with the same number of runs; the change description gives per-call times of the old verbs only, no hub load before, and defers the after figure to after the merge.
    fix: Leave the code in place and defer this finding to the run's parent. The missing figure is the machine's load (lym process count and CPU) with the same number of runs in flight, taken once with the installed old binary and once with this branch's binary. Neither the fixer nor this branch's tree can produce it. The parent rules whether it is taken before landing or accepted as a board note for after the merge.
  - id: F7
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: "The board entry asks what one call spends its time on (process start, config and hub loading, git, board or creel reads); the measurement table gives wall and CPU totals only and infers the split."
    fix: In the measurement section of _lym/landing/summary.md, state that only wall and CPU totals per call were taken and that the split between process start and wiring is inferred from the empty-directory calls, not measured. The removed verbs no longer exist on this branch, so no new split can be taken here.
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/reedcli/watchdog.go#enterSession
    summary: A transient failure of geom.Buttons() at entry, such as an unreadable board or origin record, leaves the session without orch toggles for as long as the daemon watches it, logged at Debug only; before, every attach re-pinned the orch directory.
    fix: "In internal/reedcli/watchdog.go, record in watchedSession that the place read failed. On each non-idle discovery cycle in runWatchdogLoop, read the place again for such an entry through its engine's geometry, and on success set its orchDir and call `roster.enter(name, orchDir)`. Log the first failure per session at Warn rather than Debug."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/reedengine/buttonrow.go:24
    summary: The orchDirOption comment still says the Slack and autonomy toggles read their orch's state through @lym_orch_dir, but they now read the pushed @lym_slack_state and @lym_autonomy_state, and only the autonomy click reads @lym_orch_dir.
    fix: In internal/reedengine/buttonrow.go lines 24-29, replace the first two comment lines with one saying @lym_orch_dir is the directory the autonomy toggle's click changes into, and drop the claim that the toggles read their state through it.
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/hubgeom/autonomy.go:46
    summary: The AutonomyQuietly doc justifies its Debug-only logging by a reader that runs in a fresh process at each poll, but the diff removed that reader and its one caller is now the long-lived watchdog's bar push.
    fix: "In internal/hubgeom/autonomy.go lines 46-48, replace the two sentences about a fresh process at each poll with one stating the reason that holds now: it serves a display-only reader that reads at every wake of a long-lived loop, for which a failed read is no warning."
---

### [BLOCKING] The bar push never re-sets a recreated session's fields

**Location:** `internal/reedcli/barpush.go#runBarPush`, with `internal/reedengine/barstate.go#PushBarState`

**Issue:** `PushBarState` keeps a session's pushed state in `held` whenever its name is still in `next` (`barstate.go`, the loop over `pushed.Sessions`).
`barStatePushes` then sets nothing for a name whose computed lines are unchanged.
In two cases the new session has none of the options:
- A session is killed and booted again under the same name between two bar wakes, which come 5 to 30 s apart.
  This happens whether the discovery loop saw a leave and an enter or missed both.
- The hub's tmux server dies and reboots while the watchdog lives.
  Idle listings `continue` without any departure, so `known` and the roster keep every name, and `@lym_sync_status` is assumed set too.

A prime or beam session then draws no slack or autonomy toggle and away unlit until some field's text changes, which may never happen.
The focus directive's first question is answered: yes.

### [MEDIUM] Toggles drawn in a button-less prime or beam session cannot be clicked

**Location:** `internal/reedengine/buttonrow.go#composeButtonRowLocked`

**Issue:** `enterSession` now gives every prime and beam session an orch, so its toggles draw.
`pinButtonRowLocked` sets `@lym_orch_dir` and `@lym_button_dir` only when the row has entries (`buttonrow.go:97-102`, `180-186`).
The autonomy click (`panebin.go:299`) and the Slack click (`panebin.go:247`) change into those options, so in such a session they run outside the worktree and are refused.
Before, the `#()` jobs got an empty `--dir` there and drew no toggle.
The change description names the new drawing as intended but not the dead clicks.

### [MEDIUM] A newly entered session waits up to 30 s for its toggles

**Location:** `internal/reedcli/barpush.go#barRoster`

**Issue:** `roster.enter` wakes nothing.
`runBarPush` wakes only on its context, the bar signal and its timer, which may be backed off to `barPushCeiling`.
The cold boot's discover signal wakes the discovery loop, not the push, so a fresh session shows no orch toggles for up to 30 s after it is entered.
The old jobs drew it within one redraw.

### [MEDIUM] The autonomy word mapping lost its test

**Location:** `internal/reedcli/barpush.go#autonomyToggleWords`

**Issue:** `TestAutonomyToggle`'s `wantWord` column pinned each level's word through `autonomyToggleWord`.
The diff moves the map into reedcli and deletes the column.
No other test reads `autonomyToggleWords` or `autonomyStateLine`, and no commit carries a `Loosened-Check:` trailer.

### [MEDIUM] Claude Code's status line and the dobby/creel run-state reading are left out on the writer's own call

**Location:** `_lym/landing/summary.md`

**Issue:** The entry's observed processes include `lym claude statusline`.
Its design asks that "the bars are pushed, never polled" and that the watchdog read run state from the dobby's and creel's records.
The diff pushes the three tmux jobs only.
The change description declares Claude Code's status line out of scope, but no ruling or added entry backs that.
None of the pushed fields is run state.

### [MEDIUM] No load report before and after with the same number of runs

**Location:** `_lym/landing/summary.md`

**Issue:** The entry asks to "Report the load before and after with the same number of runs".
The change description gives per-call times of the old verbs, no hub-wide load before, and defers the after figure to after the merge.

### [LOW] The per-phase split of a call's time was not measured

**Location:** `_lym/landing/summary.md`

**Issue:** The entry asks what one call spends its time on, phase by phase.
The table holds totals per call.
The split is inferred ("so process start and wiring dominate") but reads as measured.

### [LOW] A failed button-place read at entry is never retried

**Location:** `internal/reedcli/watchdog.go#enterSession`

**Issue:** `geom.Buttons()` is read once per entry, and a failure leaves the session without an orch for as long as the daemon watches it.
The failure is logged at Debug only.
Before, each attach re-pinned `@lym_orch_dir`.

### [LOW] Stale `@lym_orch_dir` comment

**Location:** `internal/reedengine/buttonrow.go:24`

**Issue:** The comment says both toggles "also read that orch's state" through the option, which the pushed options replaced.

### [LOW] Stale reason in the `AutonomyQuietly` doc

**Location:** `internal/hubgeom/autonomy.go:46`

**Issue:** The doc's reason for Debug-only logging describes the removed per-poll process.
Its one caller is now the watchdog's bar push.

## Rejected

- lens:code-affected-set's typing-lag study test finding (`docs/research/reed/typing-lag/typinglag_linux_test.go`): the test carries `//lym:only darn-write` and "runs only by hand", so no gate runs it. The study is a measurement record of the run it reports. This change neither acts on nor declines the study's recommendation, as the change description states, so `PATTERN-research-preamble` asks for no preamble update.

## Focus verdicts

- The bar's formats, question 4: not a defect.
  `#{?#{@lym_sync_status},#{@lym_sync_status} ,}` draws the value as the job output was drawn.
  The sync text holds no `#` or style sequence, and the toggle lines are only matched.
- Sources running in the long-lived watchdog, question 3: they spawn no process.
  `lymcwd.ResolveWorktree`, `fabricengine.PrimeName` and the Slack wiring read git files through `dotgit`.
  Nothing they read is cached for the process's life.
  `hubgeom.SlackGeometry` builds a fresh area judge per call, which can walk `/proc` once per orch session per wake.
  That costs CPU but is no correctness defect, so it raises no finding.
- Merge danger, question 5: the `two-way` door and the `reed` blast radius hold.
  The diff changes no record or board format another binary reads, and it pushes nothing outward.
  A stale server's pinned jobs and an older watchdog end at the first re-pin and at the binary-replaced retirement.
