```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each hunk of the diff to the F5, F6 and F7 goal points of the decision record.

**Per change**
- C1, `docs/overview.md:1101-1102` (stored strand resumes unnarrowed): traces to F5.
- C2, `docs/overview.md:1104-1105` (prime keeps the whole domain because its verbs create, start, land and remove task worktrees): traces to F6.
- C3, `internal/areaengine/session.go:29-30` (`NarrowsToPair` doc gives the prime reason): traces to F6.
- C4, `internal/areaengine/doc.go:47-48` (package doc gives the prime reason): forced by C3. It replaces the reason C3 made stale ("no task pair to narrow to"), so it is not unrequested scope.

**Per decision** (the record has no `Added after Discussion` entries)
- F5: built by C1. The record asks for "before its hub's area was turned on, or before this change landed". The diff says "or by a binary without the session verb". "This change" in the record means the change that added the session verb. A binary without that verb is a binary from before it landed, so the wording covers the record's case and stays true after later changes. No finding.
- F6: built by C2 and C3, with C4 forced. Both sites the record names carry the reason it asks for. No finding.
- F7: no change builds it. The existing text only partly meets it (finding 1).

**Findings**

1. MEDIUM, scope, `internal/areaengine/session.go:62-63` (`SessionPlaces.Bolt` doc comment). F7 asks this comment to say that a narrowed session can still rewrite "the config, stencils, specs and board that hub-wide sessions read from the Bolt checkout". The diff leaves the comment unchanged.
   - The current text reads "the board, the specs, the hub's config and its machine-local state. It is granted whole with write, so a narrowed session can rewrite what hub-wide sessions load from it."
   - It never names stencils, so the comment does not carry the full list the record asks for.
   - The overview half of F7 is already met: `docs/overview.md:1100` names config, specs, stencils and board.
   - `_lym/landing/summary.md:15-16` claims `SessionPlaces.Bolt`'s doc comment "already said" this. That claim is inaccurate.
   - Evidence: `internal/areaengine/session.go:62-63` as read, and decision-record.md lines 26-27.
   - Fix: add stencils to `SessionPlaces.Bolt`'s comment, so it says a narrowed session can rewrite the config, stencils, specs and board that hub-wide sessions read. Then correct the summary's F7 bullet.

I created no throwaway repositories.

Tool calls:
1. `sed -n 58,66p internal/areaengine/session.go`, to read the whole `SessionPlaces.Bolt` doc comment. My context held only its first line, from a grep.
