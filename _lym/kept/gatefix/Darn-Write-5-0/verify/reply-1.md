Fixed: every comment-line finding in the report.
The wrapped or over-long comments in `internal/gatecli/farmdotnetrootmode_integration_linux_test.go`, `internal/testkit/lymbin/farm_linux.go` and `internal/testkit/lymbin/lymbin.go` now break at sentence boundaries.
`lym loom lint-comments --base e1cad7cdc00c80a56acb64064fc25b81f1adf0f6` reports ok, and the fix is committed as `fix: break wrapped and over-long comment lines at sentence boundaries`.

Left: `TestGofmt_ModuleFilesAreFormatted` in `internal/testkit`, reported by `lym gate test --gate darn-write` on tier0.
It flags `internal/farmserve/launch_linux.go:65` as not gofmt-formatted.
The report does not list it and my edits did not touch that file, so I did not chase it.
`lym loom fmt internal/farmserve/launch_linux.go` should clear it.

Tier1 of the same run passed: 1355 passed, 0 failed, 10 skipped.
