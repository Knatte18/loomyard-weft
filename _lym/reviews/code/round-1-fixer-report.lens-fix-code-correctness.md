```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checked the correctness of the F1–F3 fix commit (help strings and comments only).

**LOW**: `internal/reportengine/costsplit.go`, the `CostShare` comment's last line: "UnpricedSessions counts the group's sessions with a part of unknown cost" overstates the count for model and role–model groups.
- The count is per group of the unpriced part. `addRun` marks `unpricedGroups[group]` only when that group's own `part.costUSD == nil`.
- Take a session with `models [{opus,0.5},{sonnet,null}]`. The opus group holds that session, and the session has a part of unknown cost, but opus has `UnpricedSessions` 0.
- Wording that matches the code: "counts the sessions whose part in the group has unknown cost".
- The `doc.go` sentence "A group holding such a part counts its session" is correct.
- The help's "A session's part of unknown cost adds no dollars and counts the session as unpriced" does not name the group, but it does not state anything false.

Nothing else is wrong:
- The mean statement matches `tally.costUSD / float64(tally.runs)`.
- The claim that the split can include dollars the cells leave out matches `priceRun`.
- No behaviour or signature changed and no test was added.
- A search found nothing that pins the `Short` string.

I created no throwaway repository.

Tool calls:
1. One `grep` over `cmd`, `internal`, `docs` and `contracts` for anything pinning `cost`'s `Short` help, because my context showed no search of tests for it.
