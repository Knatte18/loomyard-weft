```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

I walked each branch of `ensureThroughArea` and found nothing wrong.

- **Status seam nil:** `status` stays the zero `AreaStatus`, so there is no skip and no live return. It goes straight to the daemon start and relay request, as before.
- **Seam set in production:** `productionStarter` sets `status` at `start.go:92`, so the terminal and unconfigured skips take effect on the prime dobby's tick.
- **Failures of each call:**
  - A forwarding read error returns unwrapped, unchanged.
  - A status error now returns before any daemon start. That is consistent with the skip logic and breaks no caller.
  - A `startCreel` error returns wrapped, as before.
- **No button, live relay:** `OutcomeLive` returns whether or not a button is on, which matches the old order (the live case came before the forwarding check).
- **No button, not live:** it returns `OutcomeForwardingOff`.
- **`StarterWithArea` signature:** the only caller is `relay_test.go:1266`, which already passes the status argument.
- **Test rows against the defect:** the review's own red-check showed the terminal-while-away row failing with the skip broken.
  - `UnconfiguredHubStartsNeither` would see steps `[creel]` instead of none if the daemon start moved before the unconfigured case.
  - `LiveRelayStillGetsItsDaemon` would see none instead of `[creel]` if the live return moved before the daemon start.
  - Both are asserted through `wantSteps`.

Throwaway repositories created: none.

Tool calls made:
1. A grep for `status:`, `StarterWithArea` and `productionStarter`. My context did not show whether production sets the `status` seam or who else calls the changed export.
