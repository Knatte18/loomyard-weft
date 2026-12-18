Fixed: `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failed because `internal/dobbyengine/doc.go` held 1003 lines.
I tightened the wording of the package doc comment and merged short lines, with no change to its content or to code, and `doc.go` now holds 1000 lines.
Two `fix:` commits carry the change.

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both pass, and `lym loom lint-comments` reports nothing.
Nothing left unfixed.
