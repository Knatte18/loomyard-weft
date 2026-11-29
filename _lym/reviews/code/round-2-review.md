---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    location: internal/hubgeom/beammodes.go#readBeamSetting
    summary: "readBeamSetting's warning names the failed per-task key bare, as the attribute \"key\" holding autonomy, pull_request or window_placement, where PATTERN-config-key-names requires the full beam.<key> name rendered by configengine.KeyName from named constants."
    fix: "In internal/hubgeom/beammodes.go readBeamSetting, change the logger.Warn attribute pair `\"key\", key` to `\"key\", configengine.KeyName(dobbyengine.ConfigSpec().Name, key)`. hubgeom already imports configengine and dobbyengine, and every caller passes a dobbyengine key constant (AutonomyKey, PullRequestKey, WindowPlacementKey). Keep the message text and the error attribute as they are."
  - id: F2
    severity: LOW
    class: decision
    carries: F7
    location: internal/boardengine/render.go#startOrder
    summary: "The entry asks for a number only on a task nothing holds. startOrder (renamed from startPlacesOf) counts pending dependencies and an open front task, but a task an adopt hold holds keeps its number, though the dobby treats it as held (heldByEntry, internal/dobbyengine/starts.go). Only summary.md records the narrowing, as the writer's own design decision, and the decision record holds no added entry on it."
    fix: "Two choices for the parent. (a) Accept the reading that leaves adopt holds out of the Queue cell, and record it. (b) Extend startOrder in internal/boardengine/render.go to treat a released task with an adopt hold as held, reading the hold through boardengine's Owners.HoldOf over the owners the render loads, and have queueCell show what holds it. Unverified: whether boardView reaches the owners' hold records without a new read. A pause entry or another machine's ownership stays outside the render either way."
prior:
  - id: F1
    status: resolved
    answer: readMaxRuns, readDesktopPlacement and readHubSettings now build their four messages with configengine.KeyName from MaxRunsKey, WindowPlacementKey and SlotsKey.
  - id: F2
    status: resolved
    answer: startOrder holds a task through b.dependencies.Pending, the rule DobbyTasks hands the dobby, and the held Queue cell lists the pending slugs alone.
  - id: F3
    status: resolved
    answer: readBeamMode returns an error only for the worktree stat; a chain, worktree, origin or landing read that fails warns and costs only the values it feeds.
  - id: F4
    status: resolved
    answer: "summary.md's Merge danger reads `**Door:** one-way` and `**Blast radius:** hub`."
  - id: F5
    status: resolved
    answer: TestBeamModes_AFailedReadCostsItsOwnValue breaks the gate slots, the run profiles, the desktop placement, the beam's autonomy and its landing record, and pins the rest as read; the max_runs exception is stated in the docs.
  - id: F6
    status: resolved
    answer: startOrder keys open front tasks by the project key, as openFront matches TaskView.Project (task.Project in DobbyTasks), and holds the parent's other tasks while the front has no place.
  - id: F7
    status: open
    answer: Held by the parent, and the decision record lists no added entry that settles it.
  - id: F8
    status: resolved
    answer: runReconcile and reconcileDefaultLayer call refreshBoardAfterReconcile, which renders once when a Result with Applied set belongs to a module holding a shown key; configcli/doc.go names reconcile.
  - id: F9
    status: resolved
    answer: TestConfigWriteRerendersTheBoard now has rows for unset, a dotted profiles key, the gate, beam and board rows, and a beam key the board does not show.
  - id: F10
    status: resolved
    answer: Commit fb7f0dee1 carries a Loosened-Check trailer naming the test and the measured counts of the dropped lines in README.md and project-beam-a.md.
---

### [BLOCKING] A beam-setting warning names its key bare

**Location:** `internal/hubgeom/beammodes.go#readBeamSetting`

**Issue:** The warning `hubgeom: a beam setting did not read, the board files show it as not read` carries `"key", key`, where `key` is `dobbyengine.AutonomyKey`, `PullRequestKey` or `WindowPlacementKey`, so the log reads `key=autonomy` rather than `beam.autonomy`.
PATTERN-config-key-names requires a key named in a message in full, rendered by `configengine.KeyName`.
The round-1 fix rendered the four other new messages through the helper and left this one.
The line came in with commit 4b5cd863b and no fix of this round touched its hunk, so the incremental rule would bar it.
The constraints section says a listed constraint's violation is BLOCKING however small and wins over the rest of the prompt, so it is raised here.

### [LOW] An adopt hold still leaves a task its queue number

**Location:** `internal/boardengine/render.go#startOrder`

**Issue:** Carried from round 1's F7, which the parent holds.
startOrder counts pending dependencies and an open front task as holds, but not an adopt hold, which the dobby's `heldByEntry` counts.
No added entry in the decision record settles it.

## Rejected

- Queue numbering against the dobby: startOrder walks `QueueOrder` as `DobbyTasks` does, holds through `Dependencies.Pending` (a slug the board no longer holds is met), and keys the open front task by the entry's project key as `openFront` does. A released, startable front task takes place 1 and its parent's other tasks follow it, which is the order the dobby starts them in. No defect.
- Settings rows: `openBeams` reaches the same open beams `readBeamModes` asks the reader for, through the README's section walk. `readMaxRuns` judges its source over `Dirs{Anchor}`, which holds both the worktree and local layers, so a locally set value reads as the worktree's own.
- `TestBeamModes_AFailedReadCostsItsOwnValue` leaves the chain, `NamedWorktree` and origin-record failure paths without a test, and `TestConfigWriteRerendersTheBoard` drives neither the reconcile re-render nor the menu save. A hub-wide `--set` or reconcile whose commit or push fails after the file is written returns non-zero and skips the re-render. Each would be below BLOCKING, so this incremental round does not raise them.
- Merge danger: `one-way` and `hub` cover a config write that now takes the board write lock and starts the board's pusher.
- Loosened checks: the dropped assertions of the beam modes render test carry the measured trailer of fb7f0dee1, and the test's remaining assertions match its new name and doc comment.
- The tier-1 tests of `internal/hubgeom`, `internal/configcli` and `internal/boardengine` pass through `lym gate test`.
