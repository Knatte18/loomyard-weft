```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour the diff adds, find the test that pins it.

**Critical behaviours and the tests that pin them**

1. A rules write stores `repo-orch-rules` and the envelope names that slug.
   - Pinned by the `NewEntry` and `ReplaceKeepsOrder` rows of `TestApplyOrchRules` (`internal/orchcli/rules_test.go:77-78`).
   - Also pinned by `TestOrchIntegration_RulesStoreInHeddle` (`internal/orchcli/rules_integration_test.go:44-55`).
   - Both compare against the `orchRulesSlug` constant, not a literal. The test that asserts the envelope this way existed before this diff, so it is no new finding.
2. On a hub with an `orch-rules` entry, a write removes it, so the rules never render twice.
   - Pinned by the `LegacyEntryTakenOverWithItsOrder` row, plus the new no-legacy assertion that every row runs (`rules_test.go:101`, `:115-117`).
3. The entry taken over keeps the legacy entry's render order.
   - Pinned by `LegacyEntryTakenOverWithItsOrder`, which sets prior order 7 and expects 7, not `orchRulesOrder` (`rules_test.go:101`).
4. A blank write on a hub that holds only the legacy entry clears it.
   - Pinned by `BlankClearsLegacyEntry` (`rules_test.go:102`).
5. No entry other than the legacy one is touched.
   - Pinned by the existing `house` check on every row (`rules_test.go:118-120`).
6. The legacy entry keeps rendering until the next write.
   - No code changed for this: heddle renders any repository entry. No test is needed.
7. A hub that holds both slugs: the legacy one is dropped and the new one keeps its order.
   - No row covers this. A break here would not land wrong code, lose data or corrupt a record, so it is no finding.

**Test economy and loosening**
- The new cases are two rows and one assertion in the existing table test, not new tests, so there is no narrow-test finding.
- No assertion, tolerance or limit was widened or removed. The `text` field change is only realignment.
- `TestApplyOrchRules` still checks what its name says.
- No test asserts the prose the diff changes: the shipped `lym-plan-edits-before-gate` text, the darn after-measurement line, "tapestry-sized" or "per its autonomy file". So no test went stale and no new prose assertion was added.

**Findings:** none.

**Tool calls**
- One grep over `*_test.go` for the changed prose phrases and the old `orch-rules` slug literal. My inherited context showed no search of the tests for prose assertions.

I created no throwaway repositories.
