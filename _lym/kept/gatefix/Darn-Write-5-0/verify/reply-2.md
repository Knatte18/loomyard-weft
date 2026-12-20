Fixed:

- `cmd/lym.TestCLIForm_EveryCommand`: the `lym peer ram-root` usage line is now `ram-root [<size-mb>]` in `internal/peercli/cli.go`; the help text and examples still describe `auto`. Committed as a `fix:` commit.

Left: none of the listed failures.

Checks:

- `lym gate test --gate darn-guards` passed.
- `lym gate test --gate darn-write` passed. Tier5 got no verdict on the farm (short of free space) and passed on its rerun on this machine.
- That run skipped `internal/gatecli TestNextestJUnitContract` because `cargo` is not on PATH, so the pass does not cover it.
- `lym loom lint-comments --base 06a972bbdd88af871d48b20d760d07314d17bd5c` reported ok.
