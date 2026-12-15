# Card 8 — board-open-file-names

**Rename:**
- `internal/boardcli/serveopen.go` -> `internal/boardcli/open.go`
- `internal/boardcli/serveopen_test.go` -> `internal/boardcli/openrefusal_test.go`
- `internal/boardcli/serve_linux_integration_test.go` -> `internal/boardcli/open_linux_integration_test.go`

**Uses:**
- `internal/boardcli/doc.go`

**After:**
- `6-retire-board-server`

**Intent:** Name the files after the one verb they still hold, `lym board open`.
Only each file's name and the file name its header comment opens with change.
