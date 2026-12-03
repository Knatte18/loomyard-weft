```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposals for the findings fixed as proposed (F1, F7, F8, F9). F2, F3, F4, F6 and F10 were fixed differently, and F5 was left alone.

**Findings**

1. **LOW.** Changed text: the new closed-set branch in `typeInject` (`internal/creelengine/deliver.go`, F7).
   - **Summary:** the proposal adds a second way an inject ends and a second meaning of a `true` return, and the surrounding comments still describe only the old ones.
   - **Evidence:** the doc comment on `typeInject` reads "types the inject once the receiver is idle, journaling a sending event first and the outcome after". The new branch checks no idleness, journals no `sending` event, types nothing and returns `true`.
   - `probe`'s doc comment says "It reports whether it typed something", which is false for this branch.
   - In `internal/creelengine/doc.go`, the `# Inject and interrupt` section ("The outcome is injected, unconfirmed or expired") and `# Delivery loop` ("An inject expires when its TTL runs out") give no sign that a journalled command outside the closed set expires at its first probe.
   - The behaviour holds. `run` treats `delivered` only as a reset of the probe backoff, and if the dropped inject was the last pending item, the next `probe` finds nothing pending and the worker retires.

I built no failing case for F1, F8 or F9:

- **F1:** the review's tier-2 filter ran both driver tests and both passed.
- **F8:** the new overview wording matches the rule the pattern implements.
- **F9:** `lym loom validate-description` accepted `sessions`.

Tool calls:
1. Read how `probe`'s `delivered` result is used in `deliver.go` (lines 150–200 and matching lines). My context did not show the worker's `run` loop.
2. Read the inject, expiry and delivery-loop passages of `internal/creelengine/doc.go`, and grepped test stubs for `read -r line`. My context showed neither.

I created no throwaway repositories.
