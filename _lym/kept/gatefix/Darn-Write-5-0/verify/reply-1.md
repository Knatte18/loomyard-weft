Fixed `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`:
`internal/dobbyengine/doc.go` was 1001 lines, past the 1000-line cap.
The dev-build statement now stands in the desktop launcher section's heading line in place of a bullet of its own,
so the file is 1000 lines and says the same.
Committed as `fix: keep the dobby engine package doc within the file length cap`.

`lym gate test --gate darn-guards`, `lym gate test --gate darn-write` and `lym loom lint-comments` all pass.
No failure is left.
