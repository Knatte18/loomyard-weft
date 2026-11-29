```yaml
lens: code-correctness
outcome: reported
```

Task: correctness lens over the functions and branches the diff adds or changes.

**Cases run**

- `startPlacesOf`, task with a `depends_on` slug the board no longer holds (pruned as done): **wrong**. `unmetDependencies` counts the absent slug as unmet, so the task gets no number and its cell reads ``after `slug` ``. The dobby's `Dependencies.Pending` counts it as met and starts the task.
- `startPlacesOf`, two parents, interleaved releases, one held task: correct. Places are counted per `ParentBeam` in `QueueOrder`, as `startReady` walks them.
- `startPlacesOf`, front task held by a dependency while a later task is not held: **wrong**. The later task shows `1`, but `openFront` keeps the dobby from starting anything else while the front stands.
- `queueCell`, task not released: `""`, correct. Released and held: `after ` plus the joined handles, which cannot be empty because a held task has at least one unmet dependency. Correct.
- `settingsSection` / `openBeams`:
  - beam under a plain project: correct, the recursion reaches it.
  - done beam: correct, `childProjects` skips it.
  - row order: correct, beams depth first, then the root.
- `settingCells`, beam missing from modes: every cell reads `not read on this machine`. Correct as rendering; the reason it shows is wrong in one case (finding 2).
- `settingText`:
  - `Unread`: `not read`, correct.
  - window set by `MachineSubject`: italic `(machine)`, correct.
  - own value: bold, correct.
- `hubSettingsLine`:
  - nil profiles map: `none`, correct.
  - unread slots: `not read`, correct.
  - profiles listed in sorted order: correct.
- `modeLines`:
  - root without settings: nil, correct.
  - found beam with no branch and no PR in a README section: nil, correct.
  - beam not found, `withSettings` false: nil, correct.
  - beam not found in a file header: unread line, correct.
  - done beam: nil, correct.
- `readBeamSettings`:
  - window `""` with the desktop read: takes the machine value, correct.
  - window `""` with the desktop unread: unread, correct.
  - unknown autonomy: `checkTaskSetting` rejects it, so it reads as unread rather than an empty bold cell. Correct.
- `readRootMode`, chain error: three cells unread, max runs still read. Correct.
- `readBeamMode`, origin or landing record read error: **wrong**. The whole beam is dropped, so its Settings row and file header read "not read on this machine" although the worktree is on this machine and its settings read fine.
- `readMaxRuns`:
  - hub sets the key, worktree does not: `TopLevelValue` over Dirs holding only `Anchor` reads the worktree and local layers, so set is false and the cell shows the hub-wide source. Correct.
  - worktree sets it: SetBy is the worktree's own slug, correct.
  - `LoadConfig` error: unread, correct.
- `readDesktopPlacement`, `readHubSettings`, `readMachineName` failures: each costs only its own value, correct.
- `runConfig` and `refreshBoardAfterWrite`:
  - bare `lym config` (no args): no render, correct.
  - `--print`: no render, correct.
  - refused or aborted edit (nonzero exit): no render, correct.
  - `--set` of a shown key: renders, correct.
  - shown key with no board dir: skipped, correct.
  - `OpenHub` or `Rerender` error: warns and keeps exit 0, correct.
- `writtenKeys`:
  - `--set a.b=c`: `["a.b"]`, correct.
  - `--unset x`: `["x"]`, correct.
  - editor save: nil, so every key counts, correct.
- `touchesBoardSetting`:
  - module with no shown key: false, correct.
  - dotted key under a shown top-level key: true, correct.
  - nil keys on a module with a shown key: true, correct.
- `menu` after a successful `editOne`: calls `afterWrite`, correct.

**Findings**

1. MEDIUM · design · `internal/boardengine/render.go` (`startPlacesOf` / `queueCell` via `unmetDependencies`, ~line 789). A released task whose dependency was pruned from the board gets no start number and shows ``after `slug` ``, but the dobby starts it because an absent slug counts as met. The Queue cell then contradicts the real start order.
   - Evidence: `internal/boardengine/render.go:789-797`, where `if _, found := b.bySlug[dep]; found &amp;&amp; ...` makes absent slugs unmet; `internal/boardengine/dependency.go`, where `metBelow` returns `true` for `!found`; `internal/battencli/dobbyreads.go`, where `DobbyTasks` uses `dependencies.Pending`.

2. MEDIUM · design · `internal/hubgeom/beammodes.go` (`readBeamMode`, origin and landing reads). A failed read of the beam's origin or landing record returns an error, so `BeamModes` drops the whole beam. Its Settings row then shows every cell as "not read on this machine", although those records feed no Settings cell and the worktree is on this machine. The entry says "a failed read costs its own cell", and the reason shown is wrong.
   - Evidence: diff 007, the hunks at `fabricengine.ReadOriginFor` and `pawlengine.ReadLanding`, which return `boardengine.BeamMode{}, fmt.Errorf(...)`; diff 002, `settingCells` returning `unreadBeamText` for a beam that is not found.

3. LOW · design · `internal/boardengine/render.go` (`startPlacesOf`). An open front task held by a dependency holds every other start in its worktree, but the next task nothing holds is still numbered `1`, as if it starts next.
   - Evidence: `internal/dobbyengine/starts.go` (`startReady`: `if front, open := openFront(...); open { candidates = []TaskView{front} }`); diff 002, `startPlacesOf` skipping only tasks with unmet dependencies.

Tool calls:
1. Read `RenderToDisk` and the dobby's `released`/`readyToStart`, to confirm the render gets every board entry and to see which holds the dobby's start step checks; the manifest lacked both.
