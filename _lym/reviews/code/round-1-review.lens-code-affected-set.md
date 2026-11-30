```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens on the readme-queue-number-only diff.

**Per change, the set I found and whether it is covered:**

- **`Render` signature gains `holds []Hold`.**
  - Production: `ownerset.go:342` `renderOwnerWrite`. Covered.
  - Tests: `view_test.go`, `viewer_test.go`, `boardtest/bench_test.go`. Covered.
  - No caller outside `internal/boardengine` (grep). Covered.
- **`RenderToDisk` signature gains `holds []Hold`.**
  - Production: `board.go:217`, `replay.go:590`, `ownerset.go:347`, all passing `store.holds`. Covered.
  - Tests: `render_test.go`, `beammodes_test.go`, `view_test.go`. Covered.
- **`renderOwnerWrite(boardDir, store)`.**
  - Callers: `board.go` `SetStatusPushed`, `holdwrite.go:91` `saveAndRenderOwnerWrite`, `ownerset.go` `writeOwners`, `registrysetter.go` `RegisterMachine`. All changed. Covered.
- **Hold-changing paths render with the fresh holds.**
  - `WriteHold`, `WriteAdopt`, `FixHold` and `ClearHold` all go through `saveAndRenderOwnerWrite` after mutating `store.holds` (`holdwrite.go:75`, `:333`, `:417`, `:467`).
  - The replay renders after `changeHolds` (`replay.go:590`).
  - The board critical section passes `store.holds`.
  - Covered.
- **`startOrder` moved from `newBoardView` to `renderFiles`.**
  - The other `newBoardView` caller (`view.go:128`) read only `b.queue` (`view.go:216`), never `startPlaces`. Covered.
  - The input changed from `entries` (RenderOrder's tasks) to `rendered`: the same set in a different order, and `QueueOrder` re-sorts it. Covered.
- **`startHolds` and `queueAfterPrefix` removed.**
  - No remaining reference (grep of `internal/`). Covered.
- **Queue cell output: number only, empty when held, an adopt hold counted as held.**
  - Package doc `internal/boardengine/doc.go:255-261` is updated. Covered.
  - `docs/overview.md:504-505` is not updated. **Not covered (F1).**
  - No test asserted the old `after …` text, so nothing is left wrong. Covered.
  - No stencil or skill text names the Queue cell (grep of `.md` across the repo). Covered.
- **Repository rules.**
  - PATTERN-code-conventions: `doc.go` names only its own package's `Owners.HoldOf`. OK.
  - No PATTERN entry or CLAUDE.md rule names `docs/overview.md` as a doc that must land for this kind of change (grep of `CLAUDE.md`, `PATTERN.md`, `pattern/`).
- **Declared PATTERN changes:** the directive declares none, so nothing to check.
- **Commit messages and departures:** neither commit carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed for the changes above.

**Findings:**

F1
- **Severity:** MEDIUM
- **Class:** consistency
- **Location:** `docs/overview.md:504-505`
- **Summary:** The repository's overview still says a released task's Queue cell "numbers it in start order unless a dependency or an open front task holds it, and names what holds it otherwise". After the diff the cell names nothing (it is empty), and an adopt hold also takes the number away.
- **Evidence:**
  - `docs/overview.md:504-505`.
  - `internal/boardengine/render.go:843-851` (`queueCell` returns "" with no start place).
  - `internal/boardengine/render.go:431` (`HoldOf` skip).
- **Fix:** Reword the overview line to say the cell holds the start number only, empty for a task a dependency, an adopt hold or an open front task holds.

**Tool calls:**

1. Grep for `Render`/`RenderToDisk` callers outside the package, `.md` docs naming the Queue cell or start order, and code or stencil mentions. The manifest covered production callers only, not other packages' tests or every doc.
2. Grep of `CLAUDE.md`, `PATTERN.md` and `pattern/` for a rule naming `docs/overview.md`, to settle whether that doc is a required landing. The manifest had not read those rule files for this.
