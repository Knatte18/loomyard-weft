Fixed all eight comment-format failures in report-1: each wrapped or over-long comment now breaks one sentence per line, under 120 characters.

- `internal/farmlisten/doc.go`, `internal/farmlisten/drain.go`
- `internal/farmserve/doc.go`, `internal/farmserve/update.go`, `internal/farmserve/update_integration_linux_test.go`
- `internal/gatecli/doc.go`, `internal/gatecli/farmrun_integration_linux_test.go` (two comments)

`lym gate test --gate darn-write` then passed: tier1 1423 passed, 0 failed; tier0 177 passed, 0 failed.
Committed as `fix: break farm wait comments at sentence boundaries and under the line cap`.
Nothing left unfixed.
