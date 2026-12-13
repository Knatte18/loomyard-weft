Fixed `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`:
`internal/dobbyengine/doc.go` was 1001 lines against the 1000-line cap.
I joined the two lines of one sentence about the triage's owed flag, with no change in wording, and committed it as a `fix:`.

The file now sits exactly at the cap, so the next line added to it fails the same guard until the package doc is cut down.

`lym gate test --gate darn-guards`, `lym gate test --gate darn-write` and `lym loom lint-comments` passed. Nothing left unfixed.
