# Gate fix reply

Fixed all three `PATTERN-file-length` findings of `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`:

- `internal/beamcli/dobbydeps.go`: 1139 to 1137 lines, by joining the `Reexec` wiring onto the `CheckBinary` lines.
- `internal/dobbyengine/doc.go`: 1005 to 1000 lines.
  The panicked-pass text moved from the package doc to the header of `passpanic.go`.
- `internal/dobbyengine/loop.go`: 1016 to 994 lines.
  `reexecWhenIdle` moved unchanged to `passpanic.go`.

Nothing was left unfixed.
`lym gate test --gate darn-guards`, `lym gate test --gate darn-write` and `lym loom lint-comments` pass on the committed tree.
