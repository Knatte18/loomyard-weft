# Gate fixer reply

Fixed both listed failures in commit 459652443.
Both were `text file busy`: a test wrote an executable while a parallel test forked, and the child held the write open.

- `gaterun` `TestPrebuildLymKeyedBySource/UnknownStampBuildsAgain`: the `go` wrapper script is now written under `syscall.ForkLock`.
- `viewcli` `TestViewHalts_HeaderSwitchesAndInboxActionsAct`: the server binary copy in `header_linux_integration_test.go` now goes through `lymbin.CopyExecutable`, which holds the fork lock.

No failures left.
`lym gate test --gate darn-write` passed.
It skipped two tier1 tests for a missing program or host capability, the first for `cargo` not on PATH.
`lym loom lint-comments` reported no finding.
