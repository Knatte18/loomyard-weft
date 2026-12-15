Fixed: `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failed because three files shrank under their ratchet entries.
I lowered the entries in `cmd/lym/filelength_test.go`: `internal/loomcli/landingdeps.go` to 1254, `internal/loomcli/wiring.go` to 1661 and `internal/shedadapters/bouncer.go` to 2381.
The commit is `fix: lower file-length ratchet entries for shrunken files`.

Both calls passed after the fix: `lym gate test --gate darn-guards` and `lym gate test --gate darn-write`.
Left: nothing. The worktree is clean.
