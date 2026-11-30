```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens over the round-1 change set (spec line 188, the two `summary.md` edits, and the F1, F4 and F5 test changes).

no findings

- The old "four and a half" figure and the "checklist only" claim have no remaining twin in `internal`, `contracts`, `docs` or `_lym/landing`.
- The updated doc comment of `TestChecklistPoll_WaitLineKeepsTheNoteText` matches its new rows.
- Outside this change set, so not counted as a finding: `contracts/specs/loom-status-spec.md` says the `waiting` key is added only while the state is `running`. `loomStatusExtras` also sets it for a live driver's network wait, which the corrected `summary.md` sentence now states. The spec text predates this fix, and the fix does not make it worse.

Tool calls:
1. One Bash call reading `loom-status-spec.md` lines 150-166 and grepping for twins of the changed phrases and for "network failure" in that spec; my context held only lines 170-199 of the spec and no repo-wide search for those phrases.
