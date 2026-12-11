## Batch 01-reed-record-bound-panes, attempt 1

Own-window panes sit in the session listing (windows), not in the shell-window listing (live).
Card 1's record reads therefore take `sessionPanes(live, windows)` (identity.go), not live alone.
Card 2's `recordPaneLocked` reads the strand's own record file; `killablePaneLocked` and `removedPaneIDsLocked` are the
one-line seams every kill site calls, and both list the session once through `listSessionPanesLocked`.
`ReplayStrand` switches the engine to record-pane mode only for its launch and restores the mode after.
The comment lint rewraps comments after a gate run: read identity.go, doc.go, lock.go and reconcile.go again before editing them.
A fake-tmux test that removes a pane must script list-panes so the pane drops out after kill-pane,
or the reconcile after the kill reaps it again; `recordPaneEngine` in identity_test.go does so.

Reads:
- `internal/reedengine/identity.go`: identity record scan, bindings, restore and the record-pane mode helpers
- `internal/reedengine/reconcile.go`: planReconcile, ownWindowsHoldingNoStrand and reconcileLocked
- `internal/reedengine/lifecycle.go` lines 775-876: Resume, whose launch loop moved to resumelaunch.go
- `internal/reedengine/spawn.go` lines 86-110: launchStrandLocked and its previousPaneID
- `internal/reedengine/hold.go`: EndStrandProcess, ReleaseStrandHold and RelaunchStrand
