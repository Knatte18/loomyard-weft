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
- `internal/planparser_test#writePlanFiles`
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
The subtest "a reparsed plan keeps the scope" of `TestValidate_PartScope` pins no check ID;
it stays as a subtest of `TestValidate_Findings` and asserts that `Reparse().Part` is the receiver's scope.
A row also runs `ValidateFormat` on an unapproved plan and asserts no `plan-unapproved`,
the silent side `TestValidate_FormatAndApproval` holds.
A firing row whose deleted case asserted a finding's `Ref` asserts it too,
as for `redundant-package-target`, `resign-not-member`, `verify-package-missing` and `part-spot-target`.
Every firing row whose deleted case asserted text in the finding's `Detail` asserts the same text from a literal,
absent where the case asserted it absent:
- `verify-package-missing`: `correct the Verify line`, and `pass ./internal/x` for the external test package;
- `verify-module-wide`: the `--card` gate call run in the foreground under the gate rule, and no `background`;
- `rename-namespace-pair`: `Edit cards`, `root file`, `move the pair to a card after it`;
- `path-missing`: the `spell it as "` remedy present and absent, and the absent Edit path's name;
- `directory-target`: the file self glyph remedy;
- `part-spot-target`: `**Intent:**`;
- `plan-language-mismatch`: `language:` and `language: none`;
- `glyph-malformed`: `` `language: csharp` ``;
- `uses-later-target`: the whole `Detail`, with its reorder sentence;
- `card-field-empty`: the `**Create:**` label;
- `resign-not-member`: `a namespace self glyph`;
- `pattern-entry-line-cap`: the measured length, `PATTERN-x` and the cap,
  with the cap and the lengths derived from `pattern.MaxEntryTextChars` as the deleted test derives them.

The case of `TestValidate_RootFilenameCanonicalizesEndToEnd` broke before (R9-1),
so it stays as a subtest of `TestValidate_Findings` that parses its two-card plan from disk,
asserts the parsed targets `LICENSE#` and `Makefile#`, and asserts zero findings.
The zero-findings flow reaches a check only on its silent side, so the table keeps every rule tested with at least one firing row per check ID each deleted test asserts (the goal):
the frontmatter and index checks, the card-field checks, the ref-shape and glyph checks, the handle and rename checks, the after and uses checks, the verify-line checks, the language checks, `pattern-entry-line-cap`, and the part-scope checks.
A check gets more than one firing row for a case that broke before or guards a record, read from the test it replaces:
`index-file-mismatch` with and without `first_card`, `plan-language-unrecognized` silencing every alphabet-gated check, and the order of `format-unrecognized` before `plan-unapproved`.
A second input that reaches a different branch of one check gets its own row.
A deleted test's case that asserts a check stays silent for an accepted input the golden plan does not hold becomes a row asserting zero findings of that check,
such as the rename pair under `language: none` that `TestValidate_RenamePairShape` holds silent.
A deleted case that asserts `Detail` text no other row of its check asserts gets its own row.
A deleted test's other cases, a second input reaching the same branch of one check, get no row.
`validCard`, `cardOfType`, `renameCard`, `countFor` and `materializeFiles` stay, since `ahead_test.go`, `extends_test.go`, `edittestfile_test.go` and `vocabname_test.go` use them;
any of them nothing reads after the fold goes (D5).
`TestCardID` and `TestSymbolRenamePairs` are no finding tests and stay.
The `//testtiming:keep` marker at `validate_test.go:181` goes with its test, or its reason moves onto the table when its case is a row.

Each deleted test gets its ledger line in the `planparser` section, naming its row, or naming why no row holds it.
The table parses one small plan per row from a temp dir, the silent rows included; estimate: about 2 seconds added to one `tier0` run, less than the tests it replaces.

**ImpactSummary:** Forty narrow planparser Validate tests become one table in the external test package; Validate itself and every other package are untouched.
