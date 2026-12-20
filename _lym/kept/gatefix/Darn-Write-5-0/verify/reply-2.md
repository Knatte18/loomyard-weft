Fixed: `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` — `internal/dobbyengine/doc.go` was 1002 lines.
I condensed the tenter budget alert bullets to bring it to 1000, and committed it as `fix: keep the dobby package doc within the file-length cap`.

Left: nothing.

Checks on the committed tree:

- `lym gate test --gate darn-guards`: passed.
- `lym gate test --gate darn-write`: passed, 0 failed.
  The farm skipped 32 tests for a missing program or capability, and 2 of them did not run on this machine either (`TestNextestJUnitContract` lacks cargo), so the verdict does not cover those 2.
- `lym loom lint-comments --base 6f9bb4e7fabe2d038436091827486732fadac9c7`: passed, run just before the commit.
