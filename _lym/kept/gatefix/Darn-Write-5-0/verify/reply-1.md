Fixed: `cmd/lym.TestCLIForm_EveryCommand`, where the `lym gate report` help page was 2160 bytes against a cap of 2000.
I removed the two sentences on partly carried tiers and `farm_first_runs` from `Long` in `internal/gatecli/report.go`;
the Report section of `internal/gatecli/doc.go` already states both.
The fix is committed, and `lym gate test --gate darn-write` exits 0.

Left: nothing from the report.
