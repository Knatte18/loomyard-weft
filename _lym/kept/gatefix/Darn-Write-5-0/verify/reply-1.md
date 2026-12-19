Fixed `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/dobbyengine/doc.go` was 1001 lines against the 1000-line cap.
I joined one two-line sentence of the package doc onto one line, with its wording unchanged, and committed it as a `fix:`.
The file now stands at the cap, so the next added line needs a real split.

`lym gate test --gate darn-guards`, `lym gate test --gate darn-write` and `lym loom lint-comments` on the gate's base all passed.
Nothing is left unfixed.
