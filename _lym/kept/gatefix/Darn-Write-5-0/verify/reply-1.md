Fixed `TestCLIForm_EveryCommand`: the `lym board upsert` Long text was 2016 bytes against a 2000 cap.
I shortened the `parked` line in `internal/boardcli/cli.go` to `"parked" string — the operator's park reason; "" lifts it`.
Committed as `fix: shorten the upsert help's parked line under the Long cap`.

`lym gate test --gate darn-write` now passes in tier1 and tier0 with no failures.
Nothing left unfixed.
