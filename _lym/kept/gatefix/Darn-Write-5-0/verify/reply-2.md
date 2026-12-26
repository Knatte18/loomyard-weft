Fixed: `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` (`PATTERN-file-length`).
`internal/dobbyengine/doc.go` had 1001 lines; I removed the line "The step lands nothing by itself." from the landing step,
which the bullets around it already say, so it now has 1000 (commit d857ad1de).
The file is at the cap, so the next line added to it fails the same check.

Checks: `lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both exited without failures.

Left: nothing.
