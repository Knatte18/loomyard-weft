The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/language-table-farm/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/langtable.TestParse_AFarmReferenceTakesTheOwnersBlock:
internal/langtable/langtable_test.go:144: Parse() error = language table: yaml: line 13: did not find expected ',' or ']'; want nil

github.com/Knatte18/loomyard/internal/langtable.TestParse_RefusesAMalformedTable/AnUndeclaredToolchainKind:
internal/langtable/langtable_test.go:228: Parse() error = language table: yaml: line 13: did not find expected ',' or ']'; want one containing "its farm toolchain kind \"cargo\""

github.com/Knatte18/loomyard/internal/langtable.TestParse_RefusesAMalformedTable/AFarmBlockAndAFarmReference:
internal/langtable/langtable_test.go:228: Parse() error = language table: yaml: line 14: did not find expected ',' or ']'; want one containing "has a farm block and names the farm_from"

github.com/Knatte18/loomyard/internal/langtable.TestParse_RefusesAMalformedTable/AnUnknownPlaceholder:
internal/langtable/langtable_test.go:228: Parse() error = language table: yaml: line 13: did not find expected ',' or ']'; want one containing "holds the placeholder {cache}"

github.com/Knatte18/loomyard/internal/langtable.TestParse_RefusesAMalformedTable/AFarmBlockWithNoProgram:
internal/langtable/langtable_test.go:228: Parse() error = language table: yaml: line 13: did not find expected ',' or ']'; want one containing "want at least one program name"

github.com/Knatte18/loomyard/internal/langtable.TestParse_RefusesAMalformedTable/AVersionPatternThatDoesNotCompile:
internal/langtable/langtable_test.go:228: Parse() error = language table: yaml: line 13: did not find expected ',' or ']'; want one containing "does not compile"

github.com/Knatte18/loomyard/internal/langtable.TestParse_RefusesAMalformedTable/AnUndeclaredDependencyKind:
internal/langtable/langtable_test.go:228: Parse() error = language table: yaml: line 13: did not find expected ',' or ']'; want one containing "its farm dependencies kind \"cargo-lock\""

github.com/Knatte18/loomyard/internal/langtable.TestParse_RefusesAMalformedTable/AProgramPathOutsideTheDistribution:
internal/langtable/langtable_test.go:228: Parse() error = language table: yaml: line 13: did not find expected ',' or ']'; want one containing "program_path \"../tool\""

github.com/Knatte18/loomyard/internal/langtable.TestParse_RefusesAMalformedTable/ARunSettingWithNoName:
internal/langtable/langtable_test.go:228: Parse() error = language table: yaml: line 13: did not find expected ',' or ']'; want one containing "run setting \"=1\""

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
