```yaml
lens: fix-consistency
outcome: reported
```

Task: checking that the F1 change set (the `TransportFailure` row deletion and the summary wording) agrees with its surroundings.

no findings

- The `ghrec.go:108` field comment still names both a transport failure and a failed body read. That describes the field, which the row deletion doesn't change, and `TestRecorderAndReplay_BindTheTestsOwnValues` still pins the transport case.
- The table's field comments and the test's name still hold for the one remaining row.
- The edited line in `_lym/landing/summary.md` matches what that test now covers.
- A search outside the test files found no reference to the removed row.

Tool calls:
- One `git grep` for "TransportFailure|transport failure" outside `*_test.go`, because my context did not show which docs or code comments cite the removed case.
