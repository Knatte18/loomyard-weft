Task: check the F1 change, where the `gate` closure's exit-code `Fatalf` now also prints the run records, for correctness.

**No findings.**

- `rig.records(t)` takes a `*testing.T` and returns `[]gateslot.RunRecord` (`farmrun_integration_linux_test.go:292`). That matches the call `rig.records(t)` and the `%+v` verb in the changed `Fatalf`.
- `rig` is the `*farmRig` the closure captures, and the closure's own `t` is passed in. The `Fatalf` arguments (`args`, `code`, `err`, `out`, `want`, records) line up with the six verbs.
- Concrete input: the rerun fails, so the gate exits 1 against `want` 0. The closure calls `Fatalf`. It reads the records and prints them next to the gate output, so the farm attempt's record now shows on that path.
- If `records` itself fails, it calls `t.Fatal` with its own cause, as the review accepted in its rejected item.
- The sibling test's `gate(t, 1, farmHost...)` call expects exit 1. It exits 1, so it does not reach the branch. The gate's signature is unchanged, so every caller still holds.
- The change adds no test and only widens a failure message. No assertion moved, so there is nothing to red-check.

Throwaway repositories created: none.

Further tool calls (1):
1. Grepped for the `records` method on `farmRig`. My context did not show its signature.
