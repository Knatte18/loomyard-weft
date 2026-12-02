Task: challenge the fixer's as-proposed changes (F1, F2, F3, F4, F5, F6, F7) through the fix-proposal lens.

Findings:

1. **MEDIUM**: the F4 test, `TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts` in `internal/farmserve/update_test.go` (~line 373), runs a real `#!/bin/sh` script as a tier0 test, and `update_test.go` has no linux suffix or build tag.
   - Every other test in the package that writes and runs an `#!/bin/sh` script sits in a `*_integration_linux_test.go` file (`provision_integration_linux_test.go:39`, `runsession_integration_linux_test.go:150`, `apt_integration_linux_test.go:41`).
   - On a non-Linux or noexec-tempdir host, the probe fails to exec.
   - `swap` then records a refusal for good and returns a zero `retryAt`, so the test times out after 10s instead of failing with a clear message.
   - The reviewer's own `fix` text said a seam was unverified. The fixer's seam is a real subprocess, which `testing` says only the few tests pinning that boundary should drive.
   - Parallel tests also fork concurrently in this package, so the script file written just before the exec is exposed to a known ETXTBSY race (a fork inheriting the write fd). That race would show as an intermittent probe failure, which the test does not tell apart from a wrong result.

2. **LOW**: the `FlagFarmTierParallelPerTier` message in `internal/gateslot/reinterpret.go` is wrong for a null or empty entry.
   - Case: `farm:\n  tier_parallel:\n    septim:\n`. `entry.Kind` is `ScalarNode` with value `""`.
   - The entry is flagged as `gate.farm.tier_parallel.septim holds "", a count for the tier "septim" alone`.
   - That tells the operator to move a count that does not exist. The fixer's own red-check output showed the same text, for a mapping flagged by the broken inverse condition.
   - The case is rare, and the flag still points the right way.

3. **LOW**: the `FarmTierParallelPerFarmReinterpretationID` flag only fires if the reinterpretation runs on a file the strict load already refuses.
   - The fixer did not read how `configreg` runs reinterpretations against a file that fails `CheckLoad`.
   - I did not read it either, so this is unverified. The flagging test calls the function directly.

F2, F3, F5, F6 and F7 held up. For F2, `whole()` matches `openMaps` by exact path (`internal/yamlengine/layers.go:25-27`), and farm names are dynamic, so the doc fallback is the only fix. For F3, the placeholder text passes through `keyName` as a plain string.

Calls made:
- Bash `grep` for `go:build` files and `#!/bin/sh` or `exec.Command` uses in `internal/farmserve`. My context lacked the package's build-tag and script-test conventions.

No throwaway repositories were created.
