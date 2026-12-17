## Fixed

- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/shuttleengine/run.go` was 1858 lines against a ratchet entry of 1852, and is now 1852.
  The stray lym directory setup of `NewRunner` moved unchanged into `Config.withStrayLymDirs` in `config.go`, and its doc comment was tightened.
  Committed as `fix: keep shuttle's run file within its line ratchet`.

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both exit 0, and `lym loom lint-comments` passes.

## Left

Nothing.
