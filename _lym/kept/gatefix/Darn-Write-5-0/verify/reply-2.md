# Gate fix reply

Fixed: `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`.
`internal/dobbyengine/doc.go` was 1005 lines, over the 1000-line cap.
I removed its "desktop launcher" section, which the comments in `internal/dobbyengine/launcher.go` already cover, and committed the change.

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both ran with 0 failed tests.

Left: nothing.
