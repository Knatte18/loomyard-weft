All four listed failures are fixed in one commit; `lym gate test --gate darn-write` now passes (tier1 and tier0 guard, 0 failed).

- `loomshed.TestToldGeometryInvariant_AllowlistOnly`: added `internal/langtable` to `loomshedAllowedImports`, with a comment that it is a leaf resolving no geometry.
- `planparser.TestValidate_UnrecognizedLanguageSilencesEveryAlphabetGatedCheck` and `TestValidate_LanguageRecognized/unknown_value`: both used `python` as the unknown language, and `python` is now a row of the language table. They now use `cobol`; the assertions are unchanged.
- `langtable.TestLanguageLiterals_StayInTheTableAndItsAdapters`: removed the stale `internal/langtable/` exemption, since no Go file under it holds a row's file-name literal.

Nothing left unfixed. The gate does not lint comments; I did not run `lym loom lint-comments`.
