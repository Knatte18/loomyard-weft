```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning each set-premised finding's search to confirm the fix covers every member.

Findings left unchecked: none.

no findings

- F1: the tracked `testdata/session-*.json` set is exactly the four files the review names. None holds `pr-session`, all hold `{session}`, and all are dated 2026-11-28.
- F2/F3: the `PlayOutside` callers are the two `startNoticeOrch` helpers (loomcli, battencli) and the new `playoutside_test.go`. The parent's tier1 output shows the tests that call those helpers passing. Both cleanup failures, an unanswered call and no call at all, have a row in the new test.
- F4: no `.go` or `.md` file in the repository still names `prreviewask_integration_test`.

Tool calls (a fourth and fifth attempt failed on a bad pathspec and returned nothing):
- `git grep ... ':!_lym'` for the deleted filename: failed on pathspec magic; my context lacked a repo-wide search for that name.
- `git ls-files` plus `grep` over the recordings: my context held only diff hunks, not the full file set or placeholder counts.
- `git grep ... ':!_lym'` for `PlayOutside`: failed the same way.
- `git grep` over `*.go` and `*.md` for the deleted filename, `PlayOutside` and `startNoticeOrch`: needed because my earlier search covered only Go under `internal`, from before the new test existed.
