```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round's fix change set (agreement with its surroundings).

1. **LOW** — `internal/kwinplace/places.go` (`Settle`, `updatePlaces`, F6). Both now leave an entry naming a newer window unchanged, but two siblings still promise settlement on every ending.
   - `Flow.Place`'s doc says "Every way the placement can end leaves the window's entry settled" (`flow.go`).
   - `internal/kwinplace/doc.go` says "Every way a placement ends settles its window's entry".
   - For a superseded window, the worktree's entry can stay unsettled under the newer PID. Neither sentence states that exception.

2. **LOW** — `internal/reedcli/window.go` (`handTerminalWindow`, F9). The new "checkout that belongs to no hub" branch returns nil, so `placing` stays true and `placeTerminalWindow` is never called. Under placement, neither the child nor the verb runs the window command for such a directory.
   - The file header still says "Under window placement it hands the window to the placement child, which runs the machine's window command. Otherwise it runs that command itself".
   - The `window` verb's `Long` help likewise says the placement child runs `desktop.window_command`.
   - Without placement, `placeTerminalWindow` still calls `AfterWindow` for that checkout with its anchor-only config stack.

3. **LOW** — `internal/reedcli/window.go` (F8). The relative path is made absolute only inside `handTerminalWindow`. The siblings `terminalWindowTitle(dir)` and `placeTerminalWindow(dir)` still pass the raw `dir` to `lymcwd.ResolveWorktree`.
   - For `lym reed window .`, the default title is built from `WorktreeName` "." and hub "..". That title is then handed to the child, which now resolves the real worktree name.
   - Making `dir` absolute once in `RunE` would cover all three.

4. **LOW** — `internal/reedcli/handterminalwindow_integration_test.go`. `TestHandTerminalWindow_DirectoryInNoWorktreeHandsNothing` now has a `PlainRepository` row, which is a directory inside a git worktree. The name no longer describes that row; "no hub" would.

Tool calls: one `grep` plus `cat` for other callers of the window hand-off and `AfterWindow`, `desktophook/template.yaml`, and process-group or no-hub wording in other docs; my context did not show these. No twin needing a change turned up there.
