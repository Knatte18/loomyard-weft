```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1–F4 change set against its surroundings.

no findings

I checked these and they agree:
- The new doc comment, table field and message literals in `smoke_recordseedresume_test.go` match each other and the two success messages in `resume.go`.
- `smoke_helpers_test.go`'s header still describes the file after `readRunStatus` left it.
- `jacquardrecord_integration_test.go` holds `readRunStatus` beside its only caller.
- `_lym/landing/summary.md` no longer lists the status-read helper as moved, and its other statements still hold.
- The search found no twin of the stale tag claim, the old `t.Fatalf` wording or the old "is 2." sentence in `internal/loomcli` or `_lym/landing`.

Tool calls (1 of 6):
- One `grep` over `internal/loomcli` and `_lym/landing` for twins of the changed text, because my context did not show whether other files repeat it.
