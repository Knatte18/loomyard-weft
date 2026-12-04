```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix commits (F1–F4) for code correctness. I made no further tool calls, so I read nothing beyond the inherited context.

**LOW — `assertBoardTrackedCleanBut` in `internal/hubreconcile/ensure_integration_test.go`**
- The new check passes `--untracked-files=no`, so `TestEnsure_StaleWalk` no longer sees untracked files in the board.
- The call it replaced, `assertConfigDirClean`, ran `git status --porcelain -- <configdir>` and did flag untracked files in the config dir.
- A stray untracked file there, such as a temp or backup file left by the reinterpretation, now passes.
- The gate run showed the extra dirt was only the rendered files: `.board-rendered.json`, `README.md`, `board-data.js`, `board.html` and `project-root.md`.
- Suggested fix: keep `assertConfigDirClean(t, board)` beside the new helper, or exclude just those rendered paths instead of all untracked files.
- The F3 commit carries no `Loosened-Check:` trailer. For untracked config-dir files it is looser than the call at HEAD, even though it is stricter for tracked paths.

No other findings:
- **F1:** `Actions()` in `export_test.go` compiles against the `slices` import already there. `actions.go` still uses `fmt` and `strings`, and the only remaining caller is in `stopclass_test.go`.
- **F2:** With a zero `Since`, the first tick clears `Seen` and `DueListed`, so `before-upgrade` lands in `Held`. The red-check showed the row fails without the clearing (`held []`, `seen [before-upgrade]`).
- **F4:** The only remaining use of the old name was line 220, now renamed, and no other file uses it.

No throwaway repositories created.
