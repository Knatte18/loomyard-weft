---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/hubgeom/beammodes.go:208
    summary: "Four new logger.Warn messages spell the full key names beam.max_runs, desktop.window_placement and gate.slots as string literals, which PATTERN-config-key-names forbids: a key named in a Go message is rendered by configengine's key-name helper from named constants."
    fix: "In internal/hubgeom/beammodes.go, build each of the four messages with configengine.KeyName, which hubgeom already imports, from the named constants this diff adds. Line 208 (readMaxRuns) becomes \"hubgeom: \" + configengine.KeyName(dobbyengine.ConfigSpec().Name, dobbyengine.MaxRunsKey) + \" did not read, the board files show it as not read\". Line 215 becomes \"hubgeom: the source of \" + configengine.KeyName(dobbyengine.ConfigSpec().Name, dobbyengine.MaxRunsKey) + \" did not read, ...\". Line 229 (readDesktopPlacement) uses configengine.KeyName(desktophook.ConfigSpec().Name, desktophook.WindowPlacementKey). Line 240 (readHubSettings) uses configengine.KeyName(gateslot.ConfigSpec().Name, gateslot.SlotsKey). configengine.KeyName(module, path string) string is at internal/configengine/config.go:106. Keep every message's other words and attributes as they are."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/render.go#startPlacesOf
    summary: "startPlacesOf judges a task held through boardView.unmetDependencies, which counts a depends_on slug the board no longer holds as unmet. The dobby counts such a slug as met (Dependencies.Pending), so it starts the task. The Queue cell then shows `after <slug>` and no number for a task that does start, and later tasks' numbers are off by one."
    fix: "In internal/boardengine/render.go startPlacesOf, replace `len(b.unmetDependencies(t)) > 0` with `len(b.dependencies.Pending(t)) > 0`. Pending is the rule DobbyTasks (internal/battencli/dobbyreads.go) hands the dobby, and b.dependencies is the Dependencies newBoardView builds over the same entries. Leave queueCell's held branch on unmetHandles: a task Pending holds has at least one unmet handle to show. Update startPlaces' field comment and the boardengine/doc.go Queue sentence if they say \"unmet\" where they now mean pending."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/hubgeom/beammodes.go#readBeamMode
    summary: "readBeamMode still fails the whole beam when TaskSettingChain, NamedWorktree, the origin record read or the landing record read fails. BeamModes then leaves the beam out, and every Settings cell and its file header read `not read on this machine`, though the worktree is on this machine. The origin and landing facts feed no Settings cell. The entry asks that a failed read cost only its own cell."
    fix: "In internal/hubgeom/beammodes.go readBeamMode, return an error only for the worktree stat, keeping errBeamWorktreeAbsent. For the other reads, warn and keep the beam. A TaskSettingChain error marks Autonomy, PullRequest and WindowPlacement Unread, as readRootMode does. A NamedWorktree error marks MaxRuns Unread and skips the landing read. An origin record error leaves ParentBranch empty. A landing record error leaves PullRequestNumber and PullRequestURL empty. Each warning uses logger.Warn with the slug and the error. Update readBeamMode's and BeamModes' doc comments and hubgeom/doc.go, so only an absent worktree leaves a beam out."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger section calls the door two-way. The diff makes every successful shown-key `lym config` write, and every menu save, call Board.Rerender. That runs boardCriticalSection, which renders the board files and starts the board's background pusher (internal/boardengine/board.go:90), so a config write now pushes board commits outward. The blast radius `board` also leaves out `lym config`, whose writes now take the board write lock."
    fix: "In _lym/landing/summary.md under ## Merge danger, set the door line to `**Door:** one-way` and the blast radius line to `**Blast radius:** hub`. Each line holds that word alone."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/hubgeom/beammodes_integration_test.go#TestBeamModes
    summary: "The entry's \"a failed read costs its own cell, not the whole section\" has no test. TestBeamModes pins only a hub where every read succeeds. No test makes one read fail, such as gate.slots, the run profiles, desktop.window_placement or one beam key, and checks that only that value comes back Unread while the others still read."
    fix: "In internal/hubgeom/beammodes_integration_test.go, add a tier-1 test or table rows on the same hubforge setup TestBeamModes uses, with writeMachineFile and writeFile. Write a gate machine file with `slots: 0`, which decodeConfig rejects. Write a profiles.yaml that does not parse. Write `autonomy: bogus` in the beam's own beam.yaml, which checkTaskSetting rejects. Compare the whole BeamModes with cmp.Diff against a literal want: Hub.GateSlots{Unread: true}, Hub.DefaultProfilesUnread true, the beam's Autonomy{Unread: true}, and every other value as read. The beam still appears in Beams. Once F3 lands, add a row whose beam landing record does not parse: the beam stays in Beams with its settings and an empty PullRequestNumber."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/render.go#startPlacesOf
    summary: "While an open front task of a parent stands (released or running), the dobby starts no other task of that parent (openFront and startReady in internal/dobbyengine/starts.go). startPlacesOf still numbers that parent's other tasks from 1. When the front task is running, or held by a dependency, those numbers read as if those tasks start next."
    fix: "In internal/boardengine/render.go startPlacesOf, first find each parent's open front task: Kind task, Front set, an empty or run status (IsEmptyStatus or IsRunStatus), grouped by ParentBeam. Number a parent's other tasks only while that parent has no open front task, or while its front task is itself queued and numbered. In queueCell, a released task left unnumbered for this reason and held by no dependency shows queueAfterPrefix plus the front task's handle. Update the queueCell and startPlaces comments and the boardengine/doc.go Queue sentence to match."
  - id: F7
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/boardengine/render.go#startPlacesOf
    summary: "The entry asks for a number only on a task nothing holds. The diff counts only dependencies. A task an adopt hold holds keeps its number, though the dobby treats it as held (heldByEntry, internal/dobbyengine/starts.go:66-70), and the render can read that hold from the board's owners. Only summary.md records the narrowing, as the writer's own design decision."
    fix: "Two choices for the parent. (a) Accept the dependency-only reading and record it. (b) Extend startPlacesOf to treat a released task with an adopt hold as held. The hold is boardengine's Owners.HoldOf over the owners the render already loads in readmeOwners. queueCell would show `held by <machine>` for such a task. Unverified: whether the render's Outputs or boardView reach the hold records without a new read. A pause entry or another machine's ownership stays outside the render either way."
  - id: F8
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/configcli/configcli.go#runReconcile
    summary: "`lym config reconcile --apply`, with or without `--layer default`, writes config files and can move a shown key through a move table or drop it. No board re-render follows. The configcli doc's new paragraph lists the re-rendering paths and leaves reconcile out without saying so."
    fix: "In internal/configcli/configcli.go runReconcile, after a successful apply, call refreshBoardAfterWrite(l, result.Module, nil) for each configsync.Result whose file the apply rewrote. configsync.Result carries Module (internal/configsync/configsync.go:51). Do the same in internal/configcli/hubwide.go reconcileDefaultLayer once its commit succeeds. Name reconcile in the configcli/doc.go paragraph. Unverified: which Result field tells a rewritten file from an unchanged one. Read Result in full and use that field, or refresh for every module whose Added, Removed or Updated list is non-empty."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/configcli/boardrefresh_integration_test.go#TestConfigWriteRerendersTheBoard
    summary: "TestConfigWriteRerendersTheBoard drives only `--set` of one top-level key of the desktop module. Nothing would fail if `--unset` stopped re-rendering, if a dotted key under a shown top-level key (profiles `defaults.<recipe>`) stopped matching, or if a BoardSettingKeys row other than desktop named the wrong module or key."
    fix: "Add rows to the table in internal/configcli/boardrefresh_integration_test.go. `gate --layer machine --set slots=3` wants a render. `gate --layer machine --unset slots` wants a render. `beam --layer local --set max_runs=2` wants a render. `beam --layer local --set board_tidy_every=5` leaves the README unrendered. Add a profiles row such as `profiles --layer default --set defaults.<recipe>=<profile>` only if the copied hub defines a profile it accepts. Unverified: which recipe and profile names the hubforge fixture holds, and whether a default-layer write passes the hub-write guard in this test. Keep each row's command valid, so code 0 is asserted as it is now."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/beammodes_test.go#TestRenderToDisk_ReadsTheInstalledBeamModes
    summary: "Commit 4b5cd863b removes the README and project-file line assertions of TestRenderToDisk_ShowsTheInstalledBeamModes. Its Loosened-Check trailer gives a rationale (\"no longer rendered\", \"the rendered board layout carries no test\"), not the measured cause the rubric requires."
    fix: "Add a commit in the range whose message carries a Loosened-Check trailer. It names TestRenderToDisk_ShowsTheInstalledBeamModes and states the measured cause: rendering the test's own fixture at HEAD yields no line opening `Hub-wide default:` and no two-setting mode line. Give the count of each in the README and in project-beam-a.md, read from that render. Change no test code for this finding."
---

### [BLOCKING] Config key names hard-coded in new warning messages

**Location:** `internal/hubgeom/beammodes.go:208`, with the same defect at lines 215, 229 and 240.
**Issue:** `readMaxRuns`, `readDesktopPlacement` and `readHubSettings` log `"hubgeom: beam.max_runs did not read, …"`, `"… desktop.window_placement …"` and `"… gate.slots …"` as literal strings.
`PATTERN-config-key-names` requires a key named in a Go message to be rendered by `configengine`'s one key-name helper from named constants.
This diff adds those constants itself.
`internal/configreg/keynames_enforcement_test.go` catches only bare names, so no gate flags these.

### [MEDIUM] Queue numbering disagrees with the dobby on a pruned dependency

**Location:** `internal/boardengine/render.go#startPlacesOf`
**Issue:** `unmetDependencies` (`render.go:789-797`) counts a dependency slug that is absent from the board as unmet.
`Dependencies.met` (`dependency.go`, `metBelow`: `!found` → true) counts it as met, and `DobbyTasks` hands the dobby `Pending`.
A task whose dependency was pruned as done therefore starts, while its Queue cell reads ``after `slug` `` and every later task's number is one too high.
The entry asks for the numbers "in start order".

### [MEDIUM] A failed origin or landing read still drops a beam's whole Settings row

**Location:** `internal/hubgeom/beammodes.go#readBeamMode`
**Issue:** `readBeamMode` returns an error for a failed `TaskSettingChain`, `NamedWorktree`, `ReadOriginFor` or `ReadLanding`.
`BeamModes` then leaves the beam out, and `settingCells` writes `not read on this machine` in all four cells.
That reason is false for a beam whose worktree is on this machine.
The origin and landing facts feed no Settings cell, so a landing-record failure hides four settings that read.
The entry asks that "a failed read costs its own cell, not the whole section".
The root's path already degrades per cell (`readRootMode`), but the beam's path does not.

### [MEDIUM] Merge danger calls a pushing change two-way

**Location:** `_lym/landing/summary.md`
**Issue:** `refreshBoardAfterWrite` calls `Board.Rerender`, which runs `boardCriticalSection`.
Per `internal/boardengine/board.go:90`, that renders the outputs and starts the board's background pusher.
A config write that previously touched only config files now commits and pushes board files outward.
The rubric makes a `two-way` call a finding when the diff pushes anything outward.
`lym config` writes also now take the board write lock, which the one-word blast radius `board` does not cover.

### [MEDIUM] Per-cell failure isolation has no test

**Location:** `internal/hubgeom/beammodes_integration_test.go#TestBeamModes`
**Issue:** The entry's central reliability ask is that one failed read costs one cell.
`Unread` appears in no test file.
`TestBeamModes` covers only a hub where every read succeeds.
The `BeamModes` value is data the board reads, not rendered prose, so it is owed a test.

### [LOW] An open front task holds its parent's starts, but the others are still numbered

**Location:** `internal/boardengine/render.go#startPlacesOf`
**Issue:** `startReady` restricts candidates to the open front task while one stands (`openFront`: queued or running).
A running front task, or one a dependency holds, keeps every sibling from starting.
`startPlacesOf` still numbers those siblings from 1.

### [LOW] Holds other than dependencies keep a task's number

**Location:** `internal/boardengine/render.go#startPlacesOf`
**Issue:** "Show the queue number only on a task nothing holds" is narrowed to dependencies.
An adopt hold is a hold the dobby honours (`heldByEntry`), and the render can see it.
The narrowing is the writer's own choice in the change description, and no record entry covers it.
It is left to the parent.

### [LOW] Reconcile writes skip the re-render

**Location:** `internal/configcli/configcli.go#runReconcile`
**Issue:** The entry asks for a re-render after a `lym config` write that touches a shown key, in any layer.
`reconcile --apply` is such a write when a move table moves a shown key, and it re-renders nothing.

### [LOW] The re-render test drives one module and one flag

**Location:** `internal/configcli/boardrefresh_integration_test.go#TestConfigWriteRerendersTheBoard`
**Issue:** No test drives `--unset`, a dotted key under a shown top-level key, or `BoardSettingKeys`' beam and gate rows.
A wrong module or key name in those rows would pass the gate.

### [LOW] Loosened-Check trailer gives no measured cause

**Location:** `internal/boardengine/beammodes_test.go#TestRenderToDisk_ReadsTheInstalledBeamModes`
**Issue:** The trailer on 4b5cd863b explains why the assertions went, but it states no measurement.
The rubric accepts only a measured cause for a removed assertion.

## Rejected

- Test of `startPlacesOf`'s place data (lens code-tests): the start place is observable only as README and project-file text, which only people read and no other code parses. The repository's testing standard gives that output no layout or wording test, and reaching the map would need a per-helper `export_test.go` seam.
- Nested beam sections in another project's file using the short mode line (lens code-scope F3): the entry splits README sections from project files. Every beam has its own project file, whose header carries the four settings, so the entry's "project files add window mode and `max_runs`" is met.
- Test of the menu's `afterWrite` call (lens code-tests): it would assert a call into the package's own code. `TestConfigWriteRerendersTheBoard` already pins `refreshBoardAfterWrite`, the function it calls.
- Test that a failed re-render only warns (lens code-tests): the path's only effects are a log line and the default exit code. Inducing a `Rerender` failure over a real hub needs a broken board directory, a cost that pins no output another reader relies on.
