---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-config-layers.md:135
    summary: The constraint background still says a task reads its worktree's own files first for every key but the two account keys, while the diff now passes them over for beam.window_placement too, with no update and no Pattern-Departure trailer.
    fix: "In pattern/PATTERN-config-layers.md, section `## Per-task beam settings`, rewrite the bullet at line 135 so the exception names `beam.window_placement` beside the two account keys, and add one sentence giving the reason: a task's worktree forks its `beam.yaml` from its parent, so a value there is the parent's as it stood at the fork. Keep the second line of the bullet (`its worktree file and its local file, through configengine.TopLevelValue`) as it is. Line 138 needs no change."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/configcli/configcli.go#setModule
    summary: The amended entry says `lym config beam --set window_placement` in a task worktree stops counting and its way-forward text names run_settings, but the set verb still writes the key to a task worktree's beam.yaml or local file and reports success, with no text saying it does not count.
    fix: "In internal/configcli/configcli.go `setModule`, before the worktree write (line 270) and before the `setLocal` branch (line 264), refuse a write of module `beam` whose setKeys hold `window_placement` when the worktree is a task's, note's or plain project's. The refusal says the value would not count, since that worktree's own beam.yaml never decides the key, and gives as the way forward setting `run_settings` `beam.window_placement` on the entry with `lym board upsert`, or running the set in the beam or prime above it. Add a row for the refusal to an existing configcli set test. Unverified: how configcli tells such a worktree from a beam's. `hubWriteRefusal` in hubwide.go uses `fabricengine.IsPrimeWorktree`, which does not tell a beam from a task, so the board entry's kind and beam flag must be read, through hubgeom or boardengine, as `hubgeom.TaskSettingChainFromBoard` does."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/reedcli/placewindowchild.go:210
    summary: Whenever the per-task value is empty, mode_from reads `desktop.window_placement of the machine`, though desktophook.LoadConfig may take the value from the desktop template's default `off` or the hub's desktop.yaml, which is the very off case the new log exists to explain.
    fix: "In internal/reedcli/placewindowchild.go `windowPlacementMode`, change the attribution of the inherit case from `<desktop key> of the machine` to `<desktop key> on this machine`, which is true whichever desktop layer set it. Alternatively, name the layer, if desktophook exposes where the value came from. That is unverified: desktophook.LoadConfig returns only the Config."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/reedcli/placewindowchild.go:204
    summary: The refusal's way forward says to run `lym config beam --set window_placement=<value>` in the beam or prime that sets it, which does not repair a bad value held in that worktree's local file, since the local file overrides the worktree file the command writes.
    fix: "In internal/reedcli/placewindowchild.go `windowPlacementMode`, change the outer way forward to `set it in the task's or its project's run_settings, or fix it in the beam's or prime's file the error names`, and let the wrapped error from dobbyengine's checkTaskSetting, which already names `--layer local` for a local file through beamSetCommand, carry the exact command. Keep the substring the RefusedTaskMode row of TestPlaceWindowChild asserts, or update that row's assertion to the new text."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/tasksetting_test.go:99
    summary: The two new board-entry rows widen the window_placement subtest with entry, task and runSettings fields, though the broad table TestLookupTaskSettings_BoardEntryPlaces already holds entry-place rows, including the counterpart `the task's worktree file wins over its entry`, and also checks the source index mode_from relies on.
    fix: "Move the two rows `a board entry's forked worktree file is passed over for the prime's value` and `a board entry's run_settings win over its forked worktree file` from the window_placement subtest of TestLookupTaskSettings into TestLookupTaskSettings_BoardEntryPlaces, as placeSpec rows with key WindowPlacementKey: head `{name: \"task\", entry: true, worktree: true, file: \"window_placement: off\\n\"}` (plus runSettings beamRunSettings(WindowPlacementKey, \"same\") for the second), then the prime `{worktree: true, file: \"window_placement: next\\n\"}`. Use want next with wantSource 1, and want same with wantSource 0. Then drop the entry, task and runSettings fields and their setup from the window_placement subtest. Unverified: that both rows still fail on the previous lookup once moved, though they build the same files."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/dobbyengine/tasksetting_test.go:96
    summary: The unchanged row `the task's local file wins over its parent beam's worktree file` builds the head with Entry unset, but hubgeom always builds a task's head as an Entry place, for which the local file no longer decides window_placement, so the row's name now states the opposite of what a real task does.
    fix: "In internal/dobbyengine/tasksetting_test.go, rename the row at line 96 so it names a place that is no board entry's, such as `a head with no board entry takes its local file over the beam's worktree file`."
  - id: F7
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/reedcli/placewindowchild.go:211
    summary: The `source == dobbyengine.TemplateSource` case of the mode_from switch is unreachable, since the template's window_placement is empty and the inherit case catches it first.
    fix: "In internal/reedcli/placewindowchild.go `windowPlacementMode`, delete the `case source == dobbyengine.TemplateSource:` branch and its assignment, since a template value always reaches the inherit case."
---

### [BLOCKING] The config-layers background still says a task's own files decide window_placement

**Location:** `pattern/PATTERN-config-layers.md:135`

**Issue:** The background says: "A task with a worktree on this machine reads that worktree's own files first, for every key but the two account keys".
`readsOwnFiles` (`internal/dobbyengine/tasksetting.go:339`) now passes over an entry's own files for `beam.window_placement` as well.
The decision record asks for this change, so the rule document must change with it.
No commit in the range updates the background, and none carries a `Pattern-Departure:` trailer.
The constraint document and the code it governs now disagree.

### [MEDIUM] The set verb in a task worktree still writes window_placement silently

**Location:** `internal/configcli/configcli.go#setModule`

**Issue:** The amended entry reads: "lym config beam --set window_placement in a task worktree stops counting, and its way-forward text names run_settings."
The diff makes the value stop counting at lookup.
The set verb is untouched: `setModule` and `setLocal` write the key to a task worktree's `beam.yaml` or local file, and report `edited and synced`.
The only new text naming run_settings is the lookup's refusal of a bad value (`internal/reedcli/placewindowchild.go:204`).
A valid write that no longer counts never reaches that refusal, so an operator who sets the key there gets no sign it is ignored.

### [LOW] mode_from names the machine for a desktop value that may come from the template

**Location:** `internal/reedcli/placewindowchild.go:210`

**Issue:** `desktophook.LoadConfig(dirs)` resolves `desktop.window_placement` from the template (default `off`), the hub's `desktop.yaml` and the machine file.
Every empty per-task value is attributed as `desktop.window_placement of the machine`.
An off mode from the template default is therefore logged as a machine setting.
That off case is the one this log line is meant to explain.

### [LOW] The refusal's way forward does not repair a value held in a local file

**Location:** `internal/reedcli/placewindowchild.go:204`

**Issue:** A bad value in a beam's or the prime's local file is refused by `fileTaskSetting`, which checks it with `local` set.
The outer text tells the user to run `lym config beam --set window_placement=<value>` there.
That writes the worktree file, and the local file still overrides it.
Only the wrapped inner error names `--layer local`.

### [LOW] New entry-place rows sit outside the broad entry-place table

**Location:** `internal/dobbyengine/tasksetting_test.go:99`

**Issue:** `TestLookupTaskSettings_BoardEntryPlaces` is the table for board-entry places.
It already holds the counterpart row for other keys, "the task's worktree file wins over its entry", and asserts `wantSource`.
The diff instead adds three fields to the window_placement subtest to build an entry head there.
Two tests now cover the same family, and the new rows do not pin the source index that `windowPlacementMode` uses for `mode_from`.

### [LOW] A kept row's name contradicts the new rule for a real task

**Location:** `internal/dobbyengine/tasksetting_test.go:96`

**Issue:** The row is named "the task's local file wins over its parent beam's worktree file" and runs on a head with `Entry` false.
`hubgeom.TaskSettingChainFromBoard` and `parentOfChain` build every task head with `Entry` true (`internal/hubgeom/tasksetting.go:73,100`).
For such a head, a task's local file no longer decides the key.
The row passes, but its name now describes behaviour a task no longer has.

### [NIT] Unreachable template case in the mode_from switch

**Location:** `internal/reedcli/placewindowchild.go:211`

**Issue:** `internal/dobbyengine/template.yaml:11` sets `window_placement: ""`.
A template-sourced value is therefore always `""` and hits the `WindowPlacementInherit` case first.
The `TemplateSource` case never runs.

## Rejected

- code-correctness F3, a worktree the board lacks has its own `beam.yaml` passed over: `parentOfChain` already builds that head as an Entry place with no entry values (`internal/hubgeom/tasksetting.go:85-100`), and its doc says its own files never set `beam.account`. Such a worktree's `beam.yaml` is forked from its parent the same way, so applying the decision's rationale to it is consistent, not a defect.

## Handler notes

- Merge danger: the door is `two-way` and the blast radius is `termwindow`. A revert restores the previous read in full, no data or record format changes, and the value set of `beam.window_placement` is unchanged.
  `readsOwnFiles` affects only `beam.window_placement` and only entry places, and `hubgeom.BeamModes` reads only the root and beams, so the board files are unaffected. No finding.
- Root cause: the `Root-Cause:` trailer on a8ce3c091 names the forked file read, and the diff removes that read.
  The change description's evidence holds against the code. Under `off`, `ArmDesktop` returned before any query and `placeLocked` recorded without a log line, after the find-window queries. That matches the three query runs with no arm and no move.
  A second window goes to its home through the existing planner (`internal/kwinplace/planner.go:168,186`) once the mode resolves.
- The claim that both new rows fail on the previous lookup holds: each builds a head whose worktree file holds `off`, which the old lookup read first.
- `TestRetileWindowMode` still checks what its comment says. The task's `beam.yaml` value is what a prime read under its own name, through `parentOfChain`, would take.
