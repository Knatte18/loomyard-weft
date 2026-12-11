```yaml
lens: fix-code-consistency
outcome: reported
```

Checked the F1/F4 change set for agreement with its callers, tests and docs.

Findings with sets left unchecked: none. F2 and F3 are decision-class and unfixed.

**MEDIUM: `_lym/landing/summary.md` still says a hub runner passes its anchor as `records`**
- Changed behaviour: `internal/shuttleengine/tenter.go` `checkTenterStart` now passes `r.cfg.RecordsDir`.
- Under `## Tests`, the description says: "`TestRunner_StartsSessionsInTenter` pins the `records` value a hub runner passes, its anchor." The test now pins a records checkout of its own, plus `records_git_dir`.
- Under `## What changes`, it says "`records`: the records worktree, whose root holds the worktree's anchor;". The fix removed that wording from `tenting.go` and `shuttleengine/doc.go`.
- It also omits that `ForAgent` now fails when a records placeholder is declared and there is no records worktree.
- If edited, run `lym loom validate-description` afterwards, as the change description rule requires.

The code callers, the `records` line at `docs/overview.md:764`, and the `lymtemp` tree line at `docs/overview.md:416` agree with the fix.

Tool calls (no throwaway repositories created):
1. Grep for anchor-as-records wording and `records_git_dir`: my context held only a truncated preview of that search.
2. Grep for `lymtemp` docs, and read of the head of `_lym/landing/summary.md`: neither was in context.
3. Read of `docs/overview.md` lines 758-767: only line 765 could be affected, and the section was not in context.
4. Grep for other readers of `Dirs.Records`, and read of `OwnSettingDirs` in `internal/hubgeom/tasksetting.go`: only grep lines for them were in context.
