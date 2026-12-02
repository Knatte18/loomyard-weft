```yaml
lens: fix-way-forward
outcome: reported
```

Lens: fix-way-forward — can every new way forward, step and test row the fix added be carried out, and does it make progress?

**[MEDIUM] The new Webster "resume runs the gate again" test row can't be shown in the test it names**

- **Changed text:** `_lym/discussion/decision-record.md`, D4 acceptance criterion. The new line reads: "at Webster's verify gate, a resume after that halt runs the gate again rather than skipping it". D4's Bound has the matching new step: "Before either site halts on a carried budget finding, it drops that command's entry through a new `verifytree` call … so a `lym loom resume` after the halt runs the gate again."
- **Problem:** The criterion puts this row in "the existing broad tests of … Webster's verify gate". That test drives a scripted `verify` seam that has no verified-tree record, so it can't show a resume no longer being skipped. Nothing in the criteria tests the new `verifytree` drop call either. As written, the drop can be missing or wrong and the row still passes, or the row can't be written at all. The resume path the fix relies on is then never checked.
- **Evidence:**
  - `internal/websterengine/verifygate_test.go:78-85`: the fake `verify` returns `f.results[...]` by call count, with no record and no `StatusSkipped` driven by tree entries.
  - `internal/websterengine/verifygate.go:184-185`: the `verify` seam is the only route into `verifytree`, and the seams list has no drop seam.
  - The skip happens only in `internal/verifytree/verify.go:387-388`, which the fake bypasses.
- **Possible fix:** Either put a row in `verifytree.Verify`'s existing broad test showing a dropped entry makes the next call run rather than skip, with Webster's test asserting only that its new drop seam is called before the halt; or reword the Webster row to that seam-level assertion.

**Outside my lens:** Weaver's plan-level verify also gets the drop, but the criterion has no matching resume row for it. That belongs to the consistency lens.

Throwaway repositories created: none.

**Tool calls:**
1. grep in `internal/websterengine` for the `verify` seam and how tests set it: my context didn't show Webster's test seam.
2. Read `internal/websterengine/verifygate_test.go:60-99`: to see whether the fake `verify` models the verified-tree record.
3. Read `internal/websterengine/verifygate.go:178-277`: to confirm the seam list and that production `verify` wraps `verifytree.Verify` with no drop seam.
