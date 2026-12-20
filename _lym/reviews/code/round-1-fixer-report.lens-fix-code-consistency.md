```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix's change set agrees with its surroundings and covers each finding's whole set.

**Sets left unchecked:**
- F1: none. The unwire, destroy and anchor-change strippers all go through `unseedGitExclude`, so they share the updated census.
- F2: none for the lym-owned links (junctions and `.scratch`).
- F3: none.

**Findings:**

1. **MEDIUM: the `internal/preflight/doc.go` package doc was not updated with F2.**
   It still says: "On the code side it skips the anchor's `.lym`, which git never tracks, even when no exclude line hides it."
   `fabricengine.Clean` now also skips any untracked link at the anchor into the pair's records worktree (`_lym`, `.scratch`, configured junctions). This branch had already edited that sentence's paragraph for `.lym`.

2. **LOW: the `ExcludeLinesToStrip` doc in `internal/fabriccore/excludelines.go` was not updated with F1.**
   It still says "sameAnchor holds the names another worktree still links at the same anchored path."
   Its input now also holds `.lym` when a sibling only has a real directory there.
   The twin comment at `internal/fabriccore/excludelines_test.go:58` says the same: "names a sibling still links at the same anchored path".

No throwaway repository was created.

Tool calls:
- grep over `internal`, `docs`, `contracts`, `cmd`, `tools` for sibling, exclude-line and worktree-clean wording: the context held no search for twin statements.
- `sed`/`grep` of `internal/preflight/doc.go`, `excludelines.go` around `ExcludeLinesToStrip`, and the unwire and anchor-change sites: the context had not shown `doc.go` or that doc comment.
