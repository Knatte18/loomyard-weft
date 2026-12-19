Fixed `internal/shedverbs.TestNoResolverNoModuleCLIInvariant_AllowlistOnly`.
`loopwait.go` imports `internal/gopanic`, a stdlib-only leaf that the earlier commit `2a059d84b` added and did not list in the allowlist.
I added it to `shedverbsAllowedImports` in `internal/shedverbs/seam_enforcement_test.go`, with a comment and a `Loosened-Check` trailer on the `fix:` commit.
Product code is unchanged.

`lym gate test ./internal/shedverbs`, `lym gate test --gate darn-write` and `lym loom lint-comments` pass.
No failure is left.
