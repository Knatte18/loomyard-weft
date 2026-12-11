verdict: approved

## Findings

- Non-blocking, 01238d0d2 `internal/boardcli/cli.go`: the `upsert` help no longer lists the `"front"`, `"on_land"` and `"discussed"` fields, so a reader of `lym board upsert --help` learns of them only from the package doc (`internal/boardcli/doc.go:24`). Nothing tests that line, the fields stay in the `Use` line, and the help-length cap itself is unchanged, so the fix keeps every test's meaning.
