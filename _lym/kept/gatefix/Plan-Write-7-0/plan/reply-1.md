Fixed all five blocking `uses-later-target` findings.
I removed the `doc.go` entries from `Uses` in the cards below, since card 11 edits those files later and so covers them (`doc-go-unlisted`).

- `7-hubview-action-runner`: `internal/viewcli/doc.go`
- `8-hubview-header-and-switches`: `internal/viewcli/doc.go`
- `9-hubview-farm-panel`: `internal/viewcli/doc.go`
- `10-hubview-runs-owned-elsewhere`: `internal/hubview/doc.go` and `internal/viewcli/doc.go`

No card's targets, scope or Intent changed.
`lym loom validate-plan --lens-review` now returns `ok: true`.

Left as they are: the three informational `create-new-unit` findings (`header.html`, `farm.html`, `dev.js`), which report the new files the cards intend to create.
