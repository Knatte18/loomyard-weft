Fixed `cmd/lym.TestCLIForm_EveryCommand`: the `Long` text of `lym machine start` was over the 2000-byte cap.
I shortened its farm-server paragraph in `internal/machinecli/cli.go`;
the package doc already says a machine that only uses another machine's farm starts no farm server.
Committed as `fix:`.

`lym gate test --gate darn-guards` and `--gate darn-write` both pass, and `lym loom lint-comments` reports nothing.
Nothing is left unfixed.
