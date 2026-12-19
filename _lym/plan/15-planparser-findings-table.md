# Card 15 — planparser-findings-table

**Create:**
- `plan:internal/planparser_test#TestValidate_Findings` -> `func TestValidate_Findings(t *testing.T)`

**Delete:**
- `internal/planparser_test#TestValidate_FormatAndApproval`
- `internal/planparser_test#TestValidate_FormatAndApprovalOrder`
- `internal/planparser_test#TestValidate_UnrecognizedLanguageSilencesEveryAlphabetGatedCheck`
- `internal/planparser_test#TestValidate_IndexFileMismatch`
- `internal/planparser_test#TestValidate_CardTypeMissing`
- `internal/planparser_test#TestValidate_CustomNotAlone`
- `internal/planparser_test#TestValidate_CardRetiredLabel`
- `internal/planparser_test#TestValidate_CardPathMalformed`
- `internal/planparser_test#TestValidate_RenameFormat`
- `internal/planparser_test#TestValidate_HandleConsistency`
- `internal/planparser_test#TestValidate_HandleMalformed`
- `internal/planparser_test#TestValidate_RenamePairShape`
- `internal/planparser_test#TestValidate_RenameMechanicMissing`
- `internal/planparser_test#TestValidate_RenameLeavesTest`
- `internal/planparser_test#TestValidate_CardMissingField`
- `internal/planparser_test#TestValidate_CardFieldEmpty`
- `internal/planparser_test#TestValidate_CardFieldOverlap`
- `internal/planparser_test#TestValidate_UsesLaterTarget`
- `internal/planparser_test#TestValidate_AfterEntries`
- `internal/planparser_test#TestValidate_RedundantPackageTarget`
- `internal/planparser_test#TestValidate_ResignNotMember`
- `internal/planparser_test#TestValidate_ImpactSummaryMultiline`
- `internal/planparser_test#TestValidate_ProsaSymbolTarget`
- `internal/planparser_test#TestValidate_CardNumbering`
- `internal/planparser_test#TestValidate_PathMissing`
- `internal/planparser_test#TestValidate_CommitSubjectMismatch`
- `internal/planparser_test#TestValidate_VerifyNestedModule`
- `internal/planparser_test#TestValidate_VerifyPackageMissing`
- `internal/planparser_test#TestValidate_LanguageMismatch`
- `internal/planparser_test#TestValidate_RenameNamespacePair`
- `internal/planparser_test#TestValidate_VerifyModuleWide`
- `internal/planparser_test#TestValidate_CustomCardBoundByGenericChecks`
- `internal/planparser_test#TestValidate_LanguageRecognized`
- `internal/planparser_test#TestValidate_BareSymbolTarget`
- `internal/planparser_test#TestValidate_DirectoryTarget`
- `internal/planparser_test#TestValidate_GlyphMalformed`
- `internal/planparser_test#TestValidate_RootFilenameCanonicalizesEndToEnd`
- `internal/planparser_test#TestValidate_IndexFileMismatch_FirstCard`
- `internal/planparser_test#TestValidate_PatternEntryLineCap`
- `internal/planparser_test#TestValidate_PartScope`

**Edit:**
- `internal/planparser_test#TestParsePlan_GoldenFixture`
- `internal/planparser#TestHandleIndexes`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Uses:**
- `internal/planparser_test#goodPlanVariant`
- `internal/planparser_test#materializeFiles`
- `internal/planparser_test#TestValidate_GoldenFixture_ZeroFindings`

**After:**
- `14-planparser-rig`

**Intent:** Fold the `Validate` finding tests of `validate_test.go` into one table, `TestValidate_Findings`, over plans the rig varies from the golden one (D4).
The golden-fixture parse, `TestParsePlan_GoldenFixture`, and `TestValidate_GoldenFixture_ZeroFindings`, which `pattern/PATTERN-sole-parsers.md` names, stay the flow.
`TestParsePlan_GoldenFixture` changes only its `//testtiming:keep` reason, which names `TestValidate_CardNumbering` and now names `TestValidate_Findings`;
so does `TestHandleIndexes`'s reason, which names `TestValidate_HandleConsistency` (D8).

Each row names a check ID and builds its plan with `goodPlanVariant`, replacing one card file or overview field of the golden plan,
then runs `Validate` against a fresh `t.TempDir()` source root that `materializeFiles` fills with the golden plan's seven paths, as `TestValidate_GoldenFixture_ZeroFindings` does, plus the files the row adds or leaves out, such as a nested `go.mod` for `verify-nested-module`;
the part-scope rows run `ValidateFormat` with a part scope.
Each row asserts the exact count of that check's findings and the card each names; a row that asserts order, such as `format-unrecognized` before `plan-unapproved`, asserts the finding sequence.
Row values come from literals, never from `Validate`'s own output.
The zero-findings flow reaches a check only on its silent side, so the table keeps every rule tested with at least one firing row per check ID each deleted test asserts (the goal):
the frontmatter and index checks, the card-field checks, the ref-shape and glyph checks, the handle and rename checks, the after and uses checks, the verify-line checks, the language checks, `pattern-entry-line-cap`, and the part-scope checks.
A check gets more than one row only for a case that broke before or guards a record, read from the test it replaces:
`index-file-mismatch` with and without `first_card`, `plan-language-unrecognized` silencing every alphabet-gated check, and the order of `format-unrecognized` before `plan-unapproved`.
A deleted test's other cases, a second input reaching the same branch of one check, get no row.
`validCard`, `cardOfType`, `renameCard`, `countFor` and `materializeFiles` stay, since `ahead_test.go`, `extends_test.go`, `edittestfile_test.go` and `vocabname_test.go` use them;
any of them nothing reads after the fold goes (D5).
`TestCardID` and `TestSymbolRenamePairs` are no finding tests and stay.
The `//testtiming:keep` marker at `validate_test.go:181` goes with its test, or its reason moves onto the table when its case is a row.

Each deleted test gets its ledger line in the `planparser` section, naming its row, or naming why no row holds it.
The table parses about forty small plans from a temp dir; estimate: about 1 second added to one `tier0` run, less than the tests it replaces.

**ImpactSummary:** Forty narrow planparser Validate tests become one table in the external test package; Validate itself and every other package are untouched.
