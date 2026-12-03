verdict: fixed

## Parent changes

## Fixes

- e229aa486 — `TestCLIForm_EveryCommand` failed because the `Long` help of `lym shuttle run` was 2088 bytes, over the 2000-byte cap; main's commit 4f3515fc8 added the `deathCause` line that pushed it over. The opening sentences and the `--output-file` paragraph in `internal/shuttlecli/run.go` now say the same thing in fewer words. The test passes in tier 2, and the `./internal/shuttlecli` tests pass.
