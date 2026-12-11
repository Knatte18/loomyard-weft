```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed by the F1–F3 fix (lens fix-code-correctness).

no findings

What I traced:

- **`restartWatchedOrch`:**
  - An unmarked state restarts with the zero note.
  - A marked state whose `readSlug` fails skips the render, warns, and restarts with empty text and the mark kept.
  - A failing `RenderExitRelaunchNote` also leaves `text` empty, since `fill` returns `""` on every error, so no partial note joins the prompt.
  - `joinNote` and `relaunchStrand` handle empty text with `exitRelaunch` set.
- **`recordSessionID`:** a replaced id clears the mark. A first fill, an unchanged id, an empty id and an unreadable reading all keep it. The strand-checked save is unchanged.
- **Callers:** the `relaunch` closure passes `c.beamSlug`. `relaunchAfterExit` is unchanged, and the diff leaves no reference to `restartExitRelaunched`.
- **Tests:** the new rows fail with the dispatch, fallback or mark clear broken, as the red-check runs in the transcript show. No test runs the one-line closure inside `watchCmd`'s `RunE`. I don't count that as a finding, because the dispatch it calls is now tested.

Tool calls:

- One `grep` of `fill` in `internal/orchengine/prompt.go` and of the note and session-id lines in `internal/orchcli/start.go`: my context did not show `fill`'s error return or how a launch with empty note text is handled.

No throwaway repositories created.
