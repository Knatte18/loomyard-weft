Fixed: `TestTmuxIsolation_EveryTestPackageRunsThroughTmuxkitMain` failed because `internal/autorunfiles` had no `TestMain`.
Added `internal/autorunfiles/testmain_test.go`, which runs the package's tests under `tmuxkit.Main`, and committed it as `fix: run the autorunfiles tests under tmuxkit.Main`.

Left: nothing.

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both exit 0, and `lym loom lint-comments` reports ok.
No loosened checks.
