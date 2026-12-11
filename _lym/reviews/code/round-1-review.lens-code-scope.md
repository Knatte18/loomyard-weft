```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I mapped the diff's changes to the goal points of the board entry, which is the answer key. The record has no `Added after Discussion` entries.

**Decisions (goal points of `## Goal`), and the changes that build each:**
- G1: a note slug with `/` or `..` reaches files outside the board. Fix: apply a no-separator, no-`..` rule to every kind's slug and to rename targets. Built by C1, C2 and C5.
- G2: a board write whose render fails reports failure after saving. Fix: render before the save, or report success with a warning. Built by C3. The "render before the save" option is built only for the in-memory render; see F2.
- G3: the board replay skips the write checks its doc promises. Fix: run the store's own removal rule, and the write rules the doc names, on each replayed change. Partly built by C4 and C5; see F1.
- G4: the board server answers 422 for a write that landed. Built by C6.
- G5: `boardserve.Run` returns with requests in flight and waits without bound. Built by C7.

**Changes and what each traces to:**
- C1: `task.go` `validateSlugIsFileName`, `ValidateEntrySlug` and the `ApplyPatch` slug-move check; `rename.go` rename-target check; `doc.go` slug-rule lines; `task_test.go` subtest; `rename_test.go` row. Traces to G1.
- C2: `decision.go` `plainDecisionFile`, which skips the record move or removal for a stored slug that names no plain file; `board_test.go` subtest `RemovalLeavesTheFileOutsideTheBoard`. Traces to G1: it closes the harm G1 names (removal deletes a file outside the board) for boards that already store such a slug.
- C3: `board.go` `checkRenders` and its doc line; `board_test.go` subtest `AWriteItsRenderRefusesSavesNothing`. Traces to G2, and to G1's third bullet (every later write fails at the render).
- C4: `replay.go` `removeEntry` now calls `checkRemovedProject` and strips `ahead_of` and `order`; the `replay.go` header and the `changeRegistry` doc; the `doc.go` replay lines; the `replay_test.go` rows for project removal and order/ahead_of. Traces to G3.
- C5: `replay.go` `addEntry` `ValidateEntrySlug` check, with its `replay_test.go` row. Traces to G1 (every kind's slug, every create path) and G3 (the slug rule on replay).
- C6: `write.go` `applyWrite` returns an entry or a warning; `server.go` `serveWrite`; `board.html` `send` applies an entry only when present; `boardserve/doc.go` 200 lines; `server_test.go` subtest. Traces to G4; the `board.html` and doc edits are forced by this change. The 200 for a project create is inside G4, whose bullet names "or the entry is not in the view".
- C7: `run.go` `ReadBound`, `ShutdownBound` and the drain-before-release order; `serveopen.go` passes the defaults; `run_test.go` fixture, changed lifecycle assertion and new subtest; `boardserve/doc.go` lifecycle lines. Traces to G5. The changed lifecycle assertion is forced by the new order.
- Nothing in the diff traces to no decision.

**Findings:**

F1
- severity: MEDIUM
- class: scope
- location: `internal/boardengine/replay.go:736-818` (`changeEntry`, `removeEntry`), with `internal/boardengine/doc.go:543-546` and `internal/boardengine/replay.go:6-8`
- summary: G3's fix says to "run the store's own removal rule, and the write rules the doc names, on each replayed change". The diff runs only `checkRemovedProject` on a removal and `ValidateEntrySlug` on an add, then rewrites both docs to drop the promise ("The promotion, park, task-creation and raddle store rules run only on a direct write"). It does not run those rules.
  - `changeEntry` still runs no project rule. A replayed kind change that takes a project off the board leaves its open members dangling, and `checkRemovedProject`'s own doc counts a kind change as taking the project off.
  - The removal rule is reimplemented inline instead of running the store's own. It strips `order`, which `Store.removeEntry` (`store.go:743-761`) does not. It refuses a `depends_on` dependent, which the store strips instead.
  - The reasons for narrowing (a commit's changes replay one at a time; session-bound rules) appear only in `_lym/landing/summary.md` "Design decisions". The record's Decisions and Rulings sections are empty, so the departure is unrecorded.
- evidence: `_lym/discussion/decision-record.md:47` (Fix line); `replay.go:770-781` (`changeEntry` checks); `replay.go:803-811`; `store.go:743-761`; `project.go:58-59`; diff 002, `doc.go` hunk at line 540.

F2
- severity: LOW
- class: scope
- location: `internal/boardengine/board.go:239-267`
- summary: G2's harm still occurs for a render that fails at the disk after the save. `RenderToDisk`'s `os.WriteFile` or `MkdirAll` can fail on a full disk or a permission error. The error then comes back through `rolledBack` for a write whose `board.json` and decision records already changed, and a retry still meets "already exists" or "not found".
  - The diff takes the record's "render before the save" option only for the in-memory render and the path guard.
  - `_lym/landing/summary.md` names the gap ("A file write that fails after the save, such as on a full disk, still returns an error"), but no ruling records it.
  - The record's other option (report a saved write whose render failed as a success with a warning) would cover this case.
- evidence: `_lym/discussion/decision-record.md:26-33`; `render.go:41-52`; `board.go:265-267`.

Tool calls: none. Throwaway repositories created: none.
