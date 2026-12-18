Fixed `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`:
`internal/dobbyengine/doc.go` had 1001 lines against the 1000-line cap.
I condensed one sentence of the package doc from two lines to one with the same meaning, and did not split the file.
Commit: `ce43b6187`.

Checks:

- `lym gate test --gate darn-guards` passed.
- `lym gate test --gate darn-write` passed.
- `lym loom lint-comments --base 529159ce1fbf3e1353e145f13fa4c8319b3ba30f` passed.

Nothing is left unfixed.
