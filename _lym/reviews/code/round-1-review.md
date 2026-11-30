---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/boardengine/export_test.go
    summary: No test pins the start order's new adopt-hold handling, so a held task keeping its number, the next task not moving up, or the adopt-fix task losing its number would all pass the suite.
    fix: "Add to internal/boardengine/export_test.go (package boardengine) a test-only function `StartPlaces(tasks []Task, holds []Hold) map[string]int` that runs `ordered, err := RenderOrder(tasks)` (panic on err), then `return newBoardView(ordered, \"\", Outputs{}, time.Time{}).startOrder(tasks, holds)`. Add one table-driven test `TestStartPlaces` in internal/boardengine/render_test.go (package boardengine_test, `tiergate.Require(t, 0)`, `t.Parallel()`), each row a few released prime tasks with distinct `Released` stamps, a holds slice and a literal want map. Rows: NoHolds numbers a, b, c as 1, 2, 3; an AdoptHold (Kind HoldKindAdopt) gives an empty map; an AdoptFixHold whose FixTask is b gives only b at 1; a task with a pending dependency is left out and the task behind it takes its number. Compare with reflect.DeepEqual. Unverified: that newBoardView accepts a zero Outputs without reading its fields during construction; the read of newBoardView in render.go shows it only stores out."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:504
    summary: The overview still says a released task's Queue cell names what holds it and that only a dependency or an open front task takes its number, which the diff no longer renders.
    fix: "In docs/overview.md replace the two lines `  A released task's Queue cell numbers it in start order unless a dependency or an open front task holds it,` and `  and names what holds it otherwise.` with `  A released task's Queue cell holds its start number and nothing else,` and `  and is empty while a dependency, an adopt hold or an open front task holds it.`"
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/boardengine/render.go#startOrder
    summary: The entry, labelled bug, asks to fix an adopt-held task keeping its start number, and no commit of the range carries the Root-Cause trailer the rubric requires.
    fix: "Make the round's fix commit carry the trailer line `Root-Cause: startOrder counted only pending dependencies and the open front task, and the render was never handed the board's adopt holds, so an adopt-held task kept its start number.` as the last paragraph of its message. Rewrite no earlier commit."
---

### [MEDIUM] The start order's adopt-hold handling has no test

**Location:** `internal/boardengine/render.go:411` (`startOrder`), seam in `internal/boardengine/export_test.go`

**Issue:** The diff makes `startOrder` skip a task an adopt hold holds, through `Owners.HoldOf`, so the tasks behind it move up and an adopt-fix hold's own fix task keeps its number.
Every `Render` and `RenderToDisk` call in the tests passes `nil` holds, and no test asserts `startOrder` or the Queue cell.
The change description's reason, that people alone read the Queue column, covers the cell's layout and wording, not the start-order judgment that mirrors the dobby's `heldByEntry`.
The rubric's Test economy bullet exempts only static prose.
Testing the returned places through a test-only seam pins that logic without asserting the README's layout.

### [MEDIUM] docs/overview.md still describes the old Queue cell

**Location:** `docs/overview.md:504`

**Issue:** The board module's overview says the cell "numbers it in start order unless a dependency or an open front task holds it, and names what holds it otherwise".
After the diff, `queueCell` returns an empty string for a task with no start place (`render.go:846`), and an adopt hold also takes the place away (`render.go:431`).
The package doc in `internal/boardengine/doc.go` was updated, but this doc was not.

### [MEDIUM] No Root-Cause trailer for a bug fix

**Location:** `internal/boardengine/render.go#startOrder`

**Issue:** The board entry carries the `bug` label, and its `## Seen` section names a defect: a released task an adopt hold holds keeps its number, although the dobby treats it as held.
Neither commit in `3f8289d59..HEAD` (`f33cb2bb1`, `2d2799163`) carries a `Root-Cause:` trailer, which the rubric requires when a decision record alone asks to fix a bug.

## Rejected

- No fork finding was rejected.
- Holistic checks with no finding:
  - The `two-way` door and the `board` blast radius hold. The README and project files are read by people, and the view projection's `Queue` field comes from `b.queue`, which the diff does not change.
  - The change description's claims hold. Every board write passes `store.holds`, `renderOwnerWrite`'s callers all held a store, and the view projection never read `startPlaces`.
  - No repository document the diff touches names the tooling.
  - No PATTERN entry is violated. `doc.go` names only its own package's `Owners.HoldOf`.
  - On the first focus entry, the render matches the dobby for adopt and adopt-fix holds, an open front task under a hold, and the per-parent count. The code-correctness report traces each case.
