Fixed: `TestCLIForm_EveryCommand` failed because `lym beam start`'s Long text was 2045 bytes against the 2000 cap.
I shortened the host-shell paragraph in `internal/beamcli/cli.go` to one sentence and committed it as `fix: shorten lym beam start Long text under the byte cap`.
The package doc in `internal/beamcli/doc.go` already describes the host-shell behaviour.

`lym gate test --gate darn-write` now passes: tier1 ran 1148 tests with 0 failed, and tier0 ran 193 with 0 failed.
Nothing was left unfixed, and the worktree is clean.
