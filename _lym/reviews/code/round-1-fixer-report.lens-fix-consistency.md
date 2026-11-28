```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix change set (F1–F4) agrees with its surroundings.

**MEDIUM: `_lym/landing/summary.md` contradicts the F1 re-record.**
- **Concerns:** the re-recorded `internal/testkit/tmuxrec/testdata/*.json` (commit `4e10c29a7`).
- **Evidence:** lines 30–33 still say "The placeholder went into the stored recordings without re-recording them" and "Their source lines stay as recorded". All four files have now been recorded again from real tmux. The source dates changed, and so did some recorded output (`#{window_name}` `tmux`→`bash` in `session-ends.json`, and a pane capture in `session-paste.json`).
- **Note:** this is a run record under `_lym`, which the fixer may not commit. If the fixer may not edit it either, the fixer-report should name it as stale.

**LOW: `_lym/landing/summary.md` line 17 leaves out the new `PlayOutside` failure.**
- **Concerns:** the F2 change in `session.go` (`answered no call`).
- **Evidence:** the summary says `PlayOutside` "fails the test at cleanup on a call the recording could not answer". It now also fails a test whose replay no call reached.

I found no other disagreement:
- The `PlayOutside` doc comment matches the cleanup logic.
- The two existing `PlayOutside` callers are the notice tests, which passed at tier1.
- `git grep` outside the testdata found no remaining reference to `prreviewask_integration`.

Tool calls:
1. `git grep` for the deleted test file name, `PlayOutside` and date references, plus a search of `_lym` for re-record wording. My context lacked any repo-wide view of twins.
2. Read `_lym/landing/summary.md`. My context did not hold the change description's text.
