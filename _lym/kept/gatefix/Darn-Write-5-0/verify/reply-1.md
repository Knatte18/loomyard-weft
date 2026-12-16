Fixed `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`:
`internal/dobbyengine/doc.go` was 1006 lines, past the 1000-line cap.
I moved its tenter policy watch and tenter budget alerts sections, unchanged, into a new `internal/dobbyengine/doc_tenter.go` as a file-level comment.
`doc.go` is now 976 lines.
Committed as `fix: split dobbyengine doc.go under the file-length cap`.

Checks run after the fix:
- `lym gate test --gate darn-guards` passed.
- `lym gate test --gate darn-write` passed.
- `lym loom lint-comments` reported ok.

Nothing was left unfixed.
