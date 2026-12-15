```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Task: check the set behind F9, the plan cards that name `internal/boardserve/owneronly_windows_test.go`, to see whether the fix left a stale Move entry elsewhere.

- F9 (Move group in card 6): the grep of `_lym/plan` outside card 6 finds no other card that lists the file, a `**Move:**` group for it, or the target `internal/hubview/owneronly_windows_test.go`. The remaining hits are prose in `00-overview.md` and `04-board-writes.md` and in the lens-review files, none of which name the test. Card 6 holds the Delete entry, the Create group and the tier line.
- F1–F8: not checked, since the review marks them resolved and the fix did not touch them.

Calls:
1. `grep -rn "owneronly_windows_test\|boardserve"` over `_lym/plan` excluding card 6, to look for other cards that name the moved test. My context holds only card 6.

No throwaway repositories created.
