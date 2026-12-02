Fixed all four comment failures in one commit, `fix: break account comments at sentence boundaries and under 120 characters`:

- `internal/boardcli/accountlisting_integration_test.go`: split the wrapped sentence into two.
- `internal/boardengine/doc.go`: split the wrapped sentence into two.
- `internal/hubgeom/listedaccount.go`: split the 120-plus-character doc line into two sentences.
- `internal/shuttleengine/claudeengine/accountkeeper_test.go`: split the file header into two sentences.

Re-ran `lym gate test --gate darn-write`: tier1 passed 4356 of 4356, tier0 passed 163 of 163, no failures.
Left nothing.
