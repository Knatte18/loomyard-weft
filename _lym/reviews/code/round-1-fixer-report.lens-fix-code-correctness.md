Task: check the fix's code correctness (`FlagFarmTierParallelPerTier`, the F3 message, the F4 test, and the doc and registration edits).

**LOW — `internal/farmserve/update_test.go`, `TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts` (line 373)**
- The test writes a `#!/bin/sh` script and runs it as the probe, in a file with no `_linux` suffix.
- The package keeps its tests that run shell scripts in `*_integration_linux_test.go` files, such as `provision_integration_linux_test.go:39` and `runsession_integration_linux_test.go:150`.
- Package files such as `launch_other.go` and `restart_other.go` show it also builds off Linux, so this tier0 test would fail there.
- It also puts a real subprocess in a cheap-tier test; I saw no seam that lets the probe pass without one.
- The test passed on Linux and failed when its code was broken, so this is a portability and placement concern only.

No other findings. Traces I ran, from the code in my context:
- **`FlagFarmTierParallelPerTier`:**
  - `farm: {tier_parallel: {tier1: 8}}` flags one line, and a mapping entry is skipped.
  - A null entry such as `septim:` is flagged with an empty value, which is correct under the new shape.
  - A missing farm or tier_parallel returns the file unchanged.
  - The red-check run with the condition inverted failed 3 rows, so the test pins both directions.
- **F3 message:** the refusal text matches the updated `config_test.go` row. The red-check run with the old form failed that row.
- **F4 test:**
  - The probe script prints `HandshakeVersion` (0), so the probe passes. The rename of the absent `RunnerBinary` then fails, `swap` returns `retryAt`, and `await` calls `closeAt(retryAt)`.
  - With `closeAt` removed, the test timed out waiting for the wait, so it is red as required.
- **F1 registration:** `configreg_test.go` expects the new ID, and the gate run over four packages passed.

Calls made: one `ls` and `grep` of `internal/farmserve` for build constraints and shell-script tests, because my context did not show the package's file layout.

No throwaway repositories created.
