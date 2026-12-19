Fixed:

- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/dobbyengine/doc.go` was 1003 lines, past the 1000-line cap.
  I removed three lines of the package doc's budget-alert section, which the doc comments in `tenterbudget.go` already state, so the file is now 1000 lines.
  I did not split the file.

Checks: `lym gate test --gate darn-guards` and `--gate darn-write` report no failed test, and `lym loom lint-comments` passes.

Left: nothing.
