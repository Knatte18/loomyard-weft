Fixed every failure in the report, comment text only, in commit `32747bab6`:

- `internal/reportcli/doc.go`: the two over-long lines (the `digest` list item and the `--since` sentence).
- `internal/reportengine/digest.go`: the wrapped comments on `operatorWaits`, `DigestGroup` and `ComputeDigest`, and the over-long lines on `BoardTasks` and `add`.
- `internal/reportengine/digestmarkdown.go`: the wrapped comment on `RenderDigestMarkdown`.
- `internal/reportengine/doc.go`: the wrapped comment in the digest section.

Nothing was left unfixed.
`lym gate test --gate darn-write` then reported no failures: tier1 251 passed, tier0 guard 168 passed.
