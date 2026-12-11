Fixed all listed failures in commit `1bc87a17c`.

The seven failing `TestFailOnCarriedToolSkips` subtests of `internal/gatecli` expected `had<program> on PATH`, with the space missing.
The product message (`whose run had dotnet on PATH`) was correct, so only the expected strings in `internal/gatecli/farmroute_test.go` changed.
No assertion was loosened.

`lym gate test ./internal/gatecli` and `lym gate test --gate darn-write` report no failures.
No failure is left.
