```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix change set for agreement with its surroundings (fix-code-consistency).

Findings whose set I left unchecked: none (F1, F2 and F3 searches rerun).

**LOW**: `internal/orchengine/restart.go:37`, the `OrchRestart` doc comment, is the twin of the changed text and was left as it was.
- It still says without qualification: "A restart of a session State.ExitRelaunch marks joins the exit note to a fresh launch's prompt and keeps the mark."
- F3 made that conditional: `restartWatchedOrch` leaves out a note it cannot make and restarts anyway.
- `internal/orchengine/doc.go` got the qualifying sentence ("A note that cannot be made is left out of such a restart, which goes on and keeps the mark."). The contract on the type the caller implements did not.

Nothing else disagrees:
- The other writers of `SessionID` and `ExitRelaunch` in `start.go` (lines 766, 842, 882, 1038) fit the updated `State.ExitRelaunch` comment.
- No reference to `restartExitRelaunched` or `TestRelaunchAfterExit` turned up in the files the search covered beyond those the fixer edited.

Tool calls:
1. grep for writers of `SessionID` and `ExitRelaunch` in orchengine and orchcli: the context had only `ExitRelaunch` hits from before the fix, not the `SessionID` writers.
2. Repo-wide grep for the exit note and the old function and test names: the context's search covered `internal/*.go` only.
3. Read of the `doc.go` residuals and open risks, plus a grep for session-id statements: the context showed only the "ended in its pane" section.

No throwaway repository created.
