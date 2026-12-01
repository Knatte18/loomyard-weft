```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals for F18 and F19 that the fixer carried out.

No findings.

- **F18:** Adding `--no-carry` does what the proposal says. It forces every tier to run (`internal/gatecli/tiers.go:126`, `internal/gatecli/scope.go:379`). Commit c8da29a65 also confirms that a `--no-carry` call keeps `-count=1` even on a tier with `test_cache: true`, so Go's own test result cache can't make a repeated run look instant either. The flag belongs to the hub's `lym`, not to the checkout being measured, so the before side at `d87a9ce24` takes it too.
- **F19:** Every wording the card now keeps is the one thing that tells that branch apart from the failure that would replace it.
  - The restore-failure fallback, `moveLymDir`, fails with `create …` or `move …` errors that don't contain `by hand` (`internal/fabricengine/anchorchange.go:323-333`).
  - The live held-lock row's pid assertion and the dead-process row's `is starting in another process` match today's rows (`anchorchange_integration_test.go:392,402`).
  - The `.scratch` target sits under the pair's code worktree (`anchorchange_integration_test.go:139`).
  - Keeping the empty own marker row doesn't contradict card 3. Card 3 line 75 assigns `OwnMarkerEmpty` to `refuseDropLocalAnchorChange`, not to `BeginAnchorChange`.
  - No other plan card mentions dropping the empty-marker row.

Tool calls:
1. Grepped the plan siblings for empty-marker and wording references, `refuseUnsettledMoveSource`, and the `noCarry` code paths. My context had no sibling cards and none of this code.
2. Read commit c8da29a65 and the test-cache docs, to check whether Go's test result cache would undo `--no-carry`. My context didn't cover the cache.
3. Read `moveLymDir`'s error wording, to check the `by hand` claim. My context showed only the refusal, not the fallback error.
