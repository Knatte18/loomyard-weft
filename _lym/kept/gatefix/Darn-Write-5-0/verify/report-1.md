The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/language-table-plan/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/loomshed.TestToldGeometryInvariant_AllowlistOnly:
internal/loomshed/seam_enforcement_test.go:113: internal/loomshed imports outside its allowlist: citations.go: github.com/Knatte18/loomyard/internal/langtable
internal/loomshed/seam_enforcement_test.go:113: internal/loomshed imports outside its allowlist: docgo.go: github.com/Knatte18/loomyard/internal/langtable
internal/loomshed/seam_enforcement_test.go:113: internal/loomshed imports outside its allowlist: gates.go: github.com/Knatte18/loomyard/internal/langtable
internal/loomshed/seam_enforcement_test.go:113: internal/loomshed imports outside its allowlist: seamtest.go: github.com/Knatte18/loomyard/internal/langtable

github.com/Knatte18/loomyard/internal/planparser.TestValidate_UnrecognizedLanguageSilencesEveryAlphabetGatedCheck:
internal/planparser/validate_test.go:236: countFor(findings, plan-language-unrecognized) = 0; want 1 — that is the finding an unrecognized language earns

github.com/Knatte18/loomyard/internal/langtable.TestLanguageLiterals_StayInTheTableAndItsAdapters:
internal/langtable/literalscan_enforcement_test.go:159: stale allowlist entry "internal/langtable/" matched nothing; remove it

github.com/Knatte18/loomyard/internal/planparser.TestValidate_LanguageRecognized/unknown_value:
internal/planparser/validate_test.go:2217: countFor(findings, plan-language-unrecognized) = 0; want 1

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
