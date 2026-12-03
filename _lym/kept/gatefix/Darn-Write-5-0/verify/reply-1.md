Fixed all the reported comment-wrap failures, in commit `fix: break the new comments at sentence ends`:

- `internal/loomcli/smoke_recordseedresume_test.go:101`
- `internal/testkit/lymbin/lymbin.go:168`
- `internal/testkit/lymbin/lymbin.go:170`
- `internal/testkit/lymbin/lymbin.go:195`

The edits change comments only.
`lym gate test --gate darn-write` then completed without error.
No failure was left.
