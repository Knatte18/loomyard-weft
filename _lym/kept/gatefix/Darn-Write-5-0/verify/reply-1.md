Fixed: `TestGofmt_ModuleFilesAreFormatted` failed on `internal/configcli/doc.go:54`, where gofmt rewrites the two-apostrophe sequence in a doc comment to a typographic quote.
The line now says "two double quotes or two single quotes", which gofmt leaves unchanged (commit `c905d45ef`).

Left: nothing.
`lym gate test --gate darn-write` passes (tier1 192 passed, guard tier0 184 passed), and the worktree is clean.
