```yaml
lens: fix-consistency
outcome: reported
```

No findings.

Checked:
- No reference remains in engine code or docs to `emptyRunLedger`, `installEmptyRunLedger`, the gone row's name or `SetAddBeforeWeftReplaceHookForTest`. The `RegisterBoltReplayer` hits are production registration (`cmd/lym/main.go`), `boardkit` and the `boardengine`/`heddleengine` tests, none of them the engine's push test.
- The engine's non-test files hold no more "so a test…", "a test can…" or "a test sets…" claims.
- The doc comment of `TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection` lists the same classes as the rows: the auth row is added and gone is removed.
- `_lym/landing/summary.md:27` agrees with the rows. The `19` and `64` figures are untouched by the change, which adds a row and deletes one with no new builder call.

Not a finding: the new summary sentence says "most assert the owed state", but the auth row asserts no owed state. That matches the review's "assert no owed state unless the row shows it", and the wording is vague but accurate.

Tool calls (2, of 6 allowed):
1. `grep` for the removed identifiers and `RegisterBoltReplayer` across `.go` and `.md` files. My context had no repo-wide view of other references.
2. `grep` for test-use phrasing in the engine's non-test `.go` files, and for gone or teardown-lock mentions in the docs. My context could not show whether another comment still claimed a test use.

I created no throwaway repositories.
