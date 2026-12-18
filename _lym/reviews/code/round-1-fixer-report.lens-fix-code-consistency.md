```yaml
lens: fix-code-consistency
outcome: reported
```

No findings for F1, F2, F4 or F5. One set was left unchecked, and F3 has a finding.

**Unchecked set:** F3's premise is "`lym gate status` shows the farm's slots from the Hello". I reran that search with a grep of `HeldFarms()` and `"slots"` across `internal/gatecli`. I did not check docs or JSON consumers of the top-level status key.

**MEDIUM — F3 fixed at one of its two sites** (`internal/gatecli/farm.go:810`, in `farmStatusOf`)
- The fix changed the per-farm `farms[].slots` to come from `queue.Pool`.
- The top-level `status["slots"]` on the same function's up path still comes from `farm.Slots`. Here `farm` is `record.Farms[0]`, taken from the Hello once.
- The old value is stale in the same way after a live resize. `lym gate status` now prints a pool in `farms[].slots` and a different one in `slots`. `record.Queue` is in scope at that line, so it is a small change.
- `farm_test.go:400` asserts `got["slots"] == 2`. It would still pass if the line were fixed, as long as the test's queue carries a matching `Pool`.

**Not a finding:** `farmssh.go:622` is the other `HeldFarms()` caller. It reads only `BuildID`, so the F3 change does not affect it.

**Not a finding:** `leaseSlots` has two callers, `scheduler.go:105` and `:147`. Both take the new at-least-one-slot floor.

Throwaway repositories created: none.

Further tool calls:
1. `grep` for `HeldFarms()`, `leaseSlots(` and `"slots"`. My context did not show the other readers of those symbols.
2. `sed` of `farmssh.go` lines 612–635 and `farm.go` lines 800–812. My context lacked the `HeldFarms` caller's use and the tail of `farmStatusOf`.
