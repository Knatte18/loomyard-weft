```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the sets the round's fixes had to cover.

**Findings left unchecked:** none. F1/F2 (reconcile test files and `fabriccore` tables), F3, F4 (the "To check by hand" items), F5 (derived figures), F6, F7 (removed assertions and their trailers) and F8 were all checked against context.

**Finding**

- `LOW`: `_lym/landing/summary.md`, "Assertions the earlier part gave up, checked again", the `ErrReplayConflict` bullet.
  The bullet answers only half of its list item. `07b2df8e6` says "no engine test asserts `ErrReplayConflict` **or `Conflicts`** on a Bolt replay, only the diverged skip and its way forward". The rewritten bullet covers the error's class mapping and the diverged skip, but says nothing about `Conflicts` on a Bolt replay. The nearest guard in context is `TestReplayFlow`'s `Verdict_ConflictedPick`, which runs over the weft (records) snapshot. The bullet should name that guard as store-independent, or state the Bolt `Conflicts` list as given up. This gap predates the round, but F4 asked for the list to be answered whole.

No other set member is missing:
- All files matching `*reconcile*_test.go` and the named core tables appear in the new file-by-file section.
- Each entry under "Coverage given up by this change" has a `Loosened-Check:` trailer on one of the two new commits.
- The table, the +47 and the -277 agree with the numstat the fixer ran (65 added, 342 deleted).

Further tool calls: none.
