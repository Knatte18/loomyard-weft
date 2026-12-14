# Fixed

- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/dobbyengine/doc.go` was 1001 lines, past the 1000-line cap.
  Removed the package doc's sentence "Its caller tells it every path it touches.", which the doc's closing told-geometry paragraph already states.
  The file is now 1000 lines, so the next line added to it needs a real split.

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both exit 0 after the fix.

# Left

Nothing.
