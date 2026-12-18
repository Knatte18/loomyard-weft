Fixed `github.com/Knatte18/loomyard/cmd/lym.TestCLIForm_EveryCommand`: the `lym machine start` Long was 2080 bytes, over the 2000 cap.
I removed two clauses from it in `internal/machinecli/cli.go`, both already stated in the `internal/machinecli` package doc: the start through a systemd user unit, and that the hubs start anyway.
`lym gate test ./cmd/lym` (tier0) passed after the edit, and the fix is committed.

No failure is left.
