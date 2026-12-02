```yaml
lens: code-scope
outcome: reported
```

Restating my task: the code-scope lens. I traced each change in the diff to the goal points of the decision record it builds.

**Decisions (goal points under `## Goal`, plus Added after Discussion entries):**
- G1: `beam.task_account` joins the per-task keys and the beam template. Only the prime's or a beam's `beam.yaml` sets it, and a plain project's entry that carries it is refused.
- G2: dobbyengine's one lookup. A task takes its pinned row, else its entry's account, else the nearest place's `task_account`, else that place's `account`. An orch takes its own account, else the nearest above.
- G3: the board's Settings table shows `task_account` and the place that set it.
- G4: the pin clauses (D9, D13). The pin marker is written only by `lym claude account set <letter>` in a task worktree and cleared by `set auto`. A row without it is read only for display.
- G5: the per-task section of PATTERN-config-layers lists `task_account`.
- G6: D14 whole. The README's account column, `board.html` (which gains the column) and `lym board list --text` show the resolved setting, and `auto → B` for a task with a row on the rendering machine.
- A1, "Lettered accounts wait for config-version-skew": orders code parts and lands no code. Nothing in this diff is needed for it, and nothing contradicts it.
- A2, "F15 config-version-skew gap": a record edit (the Open risks line). Nothing in this diff is needed for it.

**Changes and the goal point each traces to:**
- C1: `beamsetting.TaskAccountKey` and `TaskKeys` (`internal/beamsetting/beamsetting.go`) → G1.
- C2: `dobbyengine` `TaskAccountKey`, its `ConfigSpec` classification, and `""` accepted in `checkTaskSetting` (`config.go`) → G1.
- C3: the `task_account` line in `template.yaml` → G1. The reworded `account` comment is forced by G2 and G4.
- C4: the `normalizeTask` and `checkProjectRunSettings` refusals in `boardengine/task.go` → G1.
- C5: the `runprofile.RefuseAccountSetting` refusal of `task_account` → G1 ("set only in the prime's or a beam's beam.yaml").
- C6: `LookupAccount`, `LookupTaskAccount`, `LookupOrchAccount`, `lookupAccountWithPlace` and the `Pin` field of `TaskSettingChain` (`dobbyengine/tasksetting.go`) → G2.
- C7: the pin passed through `hubgeom.EngineWorktree` / `worktreeAccount` → G2 and G4.
- C8: `shuttleengine.Worktree.Account(pin)` and `HeldAccount.Pinned` → forced by G4 (the seam carrying the pin).
- C9: the claudeengine `Pinned` row, `pinOf`, `rowPin`, `decideRow`, the `SetAccount` auto/letter split and the `(pinned)` mark in `ShowAccounts` → G4.
- C10: the claudecli help text → forced by G4.
- C11: `BeamMode.TaskAccount`, the "Tasks' account" label, `BoardSettingKeys` and `readBeamSettings` (boardengine and hubgeom `beammodes.go`) → G3.
- C12: `ListedAccount.Cell`/`RowLetter`, `render.accountCell`, `ViewEntry.Account`, `board.html`, `hubgeom.ListedAccounts`/`readEntryAccounts`, and the shrunk boardcli `accountlisting.go` → G6. Removing `, runs on <n>` is forced by G6.
- C13: `pattern/PATTERN-config-layers.md` → G5. Its `ListedAccounts` bullet is forced by C12.
- C14: `docs/reference/claude-accounts.md` → forced by G1, G2, G4 and G6.
- C15: the package `doc.go` edits (boardcli, boardengine, dobbyengine, claudeengine) → forced by their changes.
- C16: the test edits → forced by C6, C9 and C12.

**Goal points and the changes that build them:**
- G1 → C1, C2, C3, C4, C5.
- G2 → C6, C7.
- G3 → C11.
- G4 → C7, C8, C9, C10.
- G5 → C13.
- G6 → C12, but only partly (finding 1).
- A1, A2 → no code needed.

Every change traces to a goal point or is forced by a traced change. There is no unrequested scope.

**Findings**

1. MEDIUM, class `scope`. Location: `internal/boardengine/board.go:425` (`View` passes `nil` modes to `buildView`).
   - Summary: G6 is only partly built. The `board.html` page that `lym board open` serves live shows each entry's own `account` field. It does not show the resolved setting or `auto → B`, which D14 asks of `board.html`.
   - Evidence:
     - `internal/boardengine/board.go:425` calls `buildView(..., b.now(), nil)`.
     - `internal/boardserve/server.go:222-227`: `serveBoard` answers `/api/board` from `s.cfg.Board.View()`.
     - `internal/boardengine/view.go` (diff 004, lines 480-482): `Account` "is the entry's own account field when the projection was built with no settings read".
     - `_lym/landing/summary.md`, under "Design decisions": the writer's own design call, not a recorded parent correction.
     - Only the rendered `board-data.js` (`board.html:102`) carries the resolved cell.
   - Fix: give the live view the resolved accounts too (for example, `View` reads the installed modes' `Accounts`), or take the departure to the parent.

Tool calls:
- `sed`/`grep` on `internal/boardserve/server.go` and `internal/boardengine/board.html`: to confirm where the live page's entry data comes from. The manifest held only the `View()` call sites, not the handler body or the page's data source.

No throwaway repositories created.
