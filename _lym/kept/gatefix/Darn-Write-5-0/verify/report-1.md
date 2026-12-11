The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/language-format-lint/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/langtable.TestShipped_PlanFactsResolveEachPlanLanguage:
internal/langtable/langtable_test.go:119: Shipped().PlanRow("dotnet") mismatch (-want +got):
langtable_test.planFacts{
Row:           "dotnet",
GlyphAlphabet: "csharp",
Kind:          s"csharp",
- 	Formatter:     s"none",
+ 	Formatter:     s"dotnet-whitespace",
}
internal/langtable/langtable_test.go:119: Shipped().PlanRow("csharp") mismatch (-want +got):
langtable_test.planFacts{
Row:           "dotnet",
GlyphAlphabet: "csharp",
Kind:          s"csharp",
- 	Formatter:     s"none",
+ 	Formatter:     s"dotnet-whitespace",
}
internal/langtable/langtable_test.go:119: Shipped().PlanRow("python") mismatch (-want +got):
langtable_test.planFacts{
Row:           "python",
GlyphAlphabet: "python",
Kind:          s"python",
- 	Formatter:     s"none",
+ 	Formatter:     s"ruff-format",
}
internal/langtable/langtable_test.go:119: Shipped().PlanRow("typescript") mismatch (-want +got):
langtable_test.planFacts{
Row:           "typescript",
GlyphAlphabet: "typescript",
Kind:          s"none",
- 	Formatter:     s"none",
+ 	Formatter:     s"node-package",
}

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
