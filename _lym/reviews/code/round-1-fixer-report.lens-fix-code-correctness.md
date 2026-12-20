```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the F1/F4 fix changed.

I found no defect in the production change, only two LOW test issues. I ran no tests; this comes from reading the code and the parent's red-check output.

Traced without a fault:
- **Lock not acquired, `heddle.json` absent or blank, or override file absent:** `ReadLayers` returns a nil error and the layers are kept.
- **Lock not acquired, `heddle.json` undecodable or `heddle.yaml` invalid:** `ReadLayers` fails and the refusal is returned, as before.
- **Lock not acquired, override file undecodable:** the layers are returned with `OverrideWarning`.
- **`BoltLockPath` or `AcquireWriteLockWithin` errors:** unchanged.
- **Callers:** `Render`, `Show`, `Passages` and `FileEntries` keep their signatures and error handling. A grep for `BoltLockWait` and `stayed locked` in tests and docs found no other test relying on the old refusal.

Findings:

1. **LOW:** `internal/heddleengine/render_test.go`, the new `renderInBackground(Renderer{BoltLockWait: time.Hour}, ...)` plus `requireFinished` step.
   - `requireFinished` fails with "render did not finish after its lock was released", but this step never releases the lock.
   - A real regression would report the wrong cause. The parent's red-check printed exactly that message at `render_test.go:734`.

2. **LOW:** the same step, against F4's premise that "dropping overridesWhole, or ANDing it wrongly, would break no test".
   - The new step catches a wrong AND, but dropping the term still breaks no test.
   - With `whole = whole && err == nil`, a whole override file still reads lock-free. An undecodable one still sets `err`.
   - An absent or blank one would skip the lock, but no assertion observes that. `ReadWaitsForTheBoltLock` runs with overrides off, and the other held-lock assertions end in the same result after the wait.
   - No shipped behaviour is wrong; only that half of the finding's premise stays open.

Tool calls: one grep over `_test.go` and `.md` files for `BoltLockWait`, `stayed locked` and the old CLI step name, because my context did not show tests or docs outside the two changed packages. I created no throwaway repositories.
