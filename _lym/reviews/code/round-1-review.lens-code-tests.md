```yaml
lens: code-tests
outcome: reported
```

Task: review this diff's tests, using the code-tests lens.

Per behaviour, the test that pins it:
- **The template ships no `defaults.pawl`.** Pinned by `TestTemplateLadder` (`Default(pawl)` must be `""`), by `TestLoad`'s no-file row (`wantDefaults`), and by `stepProfiles` in `internal/boardcli/verbs_test.go` (the `defaults` map).
- **No starting profile holds a pawl block.** Pinned by `TestTemplateLadder`'s loop over `arras` and `pawl`, which expects `Settings(profile, pawl)` to be refused. The configsync flat-fixture row "the untouched file takes the new template" compares the whole file with the new template, so it also pins this.
- **The reconcile drops the pawl blocks a hub left as shipped.** Pinned by the row "a pawl default repointed at a profile left as shipped is dropped" in `TestReconcileHubWideAt_ProfilesStillLoadAfterARecipesBlocksDrop`. If `light` kept its pawl block, the default would stay covered and no `defaults.pawl` line would be emitted, so the `wantLines` check would fail.
- **`ReinterpretPawlDefault` drops an uncovered `defaults.pawl`.** Pinned by the same row: without the rewrite, `Load()` would fail. If the wrapper passed the wrong recipe, the `wantLines` prefix `defaults.pawl: light is dropped` would not match.
- **`ReinterpretPawlDefault` keeps a default whose profile still holds a pawl block.** Pinned by the row "a pawl default naming a profile whose pawl block the operator edited stays" (`wantDefault: "light"`).
- **The shared `dropUncoveredDefault` flags a default written through an alias or a merge key.** Pinned for the shared code by `internal/runprofile/reinterpret_test.go:190` `TestReinterpretArrasDefault_HalfMergedDefaultIsFlagged`. That branch has no pawl-specific logic beyond the recipe argument, and the configsync pawl rows already pin that argument.
- **The pawl reinterpretation is registered after the arras one and before the jacquard carry.** Pinned by `TestLookup_ProfilesCarriesTheJacquardBlocksReinterpretationLast` (the IDs are compared in order).
- **The arras rewrite still behaves as before after the refactor.** Pinned by the arras rows in the configsync test and by the existing arras tests in `internal/runprofile/reinterpret_test.go`.
- **Comments and docs (`doc.go`, `docs/overview.md`, file header).** This is static prose, so the lens exempts it.

Findings: none.

Assertions I checked for loosening:
- `TestTemplateLadder` no longer asserts the per-profile `pawl code` rounds. The board entry asks for exactly that behaviour to go, and a stricter refusal assertion replaces it, so this is not a loosened check.
- `Default(pawl)` is now asserted to be `""` where it used to be `light`. That is a stricter assertion, not a looser one.

Tool calls:
1. Grepped the `*_test.go` files for tests of `ReinterpretArrasDefault`, `ReinterpretPawlDefault` and `dropUncoveredDefault`. My context did not include `internal/runprofile/reinterpret_test.go`, which I needed to confirm the alias and merge-key branch is covered.
