Fixed `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/dobbyengine/doc.go` was 1002 lines and is now 1000.
I tightened the package doc instead of splitting it:
I removed the sentence "Its caller tells it every path it touches.", which the closing told-geometry line also states,
and joined the declared-wait lines.
The file is at the cap, so the next line added to it needs a split.
The fix is committed.

`lym gate test --gate darn-guards`, `lym gate test --gate darn-write` and `lym loom lint-comments` passed.
Nothing is left unfixed.
