No findings.

Checked:
- **F1 message vs. closure doc:** The new `Fatalf` text still matches the `gate` closure's field comment. The caller at `farmdotnetumask_integration_linux_test.go:28` prints `rig.records(t)` the same way, so the two failure paths now agree.
- **Sibling test:** `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` calls `gate(t, 1, farmHost...)`, which does not reach the exit-code branch with a different `want`, so it is unaffected.
- **F2 summary:** The "two routes" text agrees with the next paragraph's "when the farm ran one". The design-decision bullet "a rerun on this machine means the farm did not pass the fixture under the umask" still holds for both routes. `lym loom validate-description` passed.

One out-of-rubric note, not a finding: the added summary line in `_lym/landing/summary.md` (`no verdict, low free space, ... not on the farm's PATH.`) runs well past 120 characters. The prose line-length rule asks for a break at a clause boundary, and the validator did not flag it.

Throwaway repositories created: none.

Tool calls:
1. Read `internal/gatecli/farmdotnetumask_integration_linux_test.go`. It is the twin caller of `rig.gate` and was not in my context.
