```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposals that the fix carried out (F1, F2, F3).

**1. LOW: `internal/orchengine/restart.go`, the `OrchRestart` doc comment (left unchanged; F3's proposal makes it stale)**
- **Summary:** it still says "A restart of a session State.ExitRelaunch marks joins the exit note to a fresh launch's prompt and keeps the mark."
- **Evidence:** after F3, `restartWatchedOrch` in `internal/orchcli/watch.go` launches with empty text when the slug read or render fails. The fix added that exception to `orchengine/doc.go` but not to this sibling comment.

**2. LOW: `internal/orchcli/watch.go`, the `restartWatchedOrch` comment "A resume's prompt carries none, since the resumed conversation already holds it."**
- **Summary:** F3's keep-the-mark fallback makes that reason false for one case.
- **Evidence:**
  - A marked fresh restart whose note cannot be made starts a new conversation without the note and keeps `ExitRelaunch: true`, as the test row `AFreshRestartGoesOnWithoutANoteItCannotMake` pins.
  - A later usage-limit or tenting resume of that session passes `fresh=false` with `onResume` unset, so the orch comes back without the note, and the conversation never held it.
  - Only a later fresh restart re-adds it.
  - Keeping the mark is sound; the comment's claim needs the exception.

I built no case against F1's clear-on-new-id rule. A first fill (including Codex, whose launch names no id) keeps the mark, `compact` keeps the session id, and a resume reuses the resumed id.

F2 was changed from the proposal (slug reader passed in as a parameter), so it is outside "fixed as proposed". I found nothing it breaks.

Tool calls: none.
