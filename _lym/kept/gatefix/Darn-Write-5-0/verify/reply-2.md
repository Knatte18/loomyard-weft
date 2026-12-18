Fixed: `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`, which flagged `internal/shedadapters/bouncer.go` at 2278 lines against its ratchet entry of 2272.

- Moved the `parentTextEngine` constant, with its doc comment, from `bouncer.go` to `escalation.go`, which defines the escalation record.
- Dropped one doc line from `renderParentReviewBlock` that repeated what its `engine` parameter already says.
- `bouncer.go` is now 2272 lines. No code behaviour changed, and the ratchet entry is untouched.
- Commit: `fix: bring bouncer.go back under its file-length ratchet`.

Checks:
- `lym gate test --gate darn-guards` passes.
- `lym gate test --gate darn-write` passes.
- `lym loom lint-comments --base b8263aaa387657a71feb0cbaae40deddaa71d05d` reports ok.
- The worktree is clean.

Left: nothing.
