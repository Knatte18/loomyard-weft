Fixed all three `PATTERN-file-length` failures of `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`, in one `fix:` commit:

- `internal/battencli/arm.go`: cut to 1107 lines by tightening comments.
- `internal/loomcli/landingdeps.go`: cut to 1061 lines by tightening a comment.
- `internal/battencli/wire.go`: lowered its ratchet entry to 1689.

No code changed besides comments and the ratchet entry.
`lym gate test --gate darn-guards`, `lym gate test --gate darn-write` and `lym loom lint-comments` pass, and the worktree is clean.

Nothing left unfixed.
