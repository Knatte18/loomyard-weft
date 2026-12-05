```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the diff's changes to the amended board entry's decisions.

**Changes in range:** none. `git log` and `git diff --stat` over `85bfd4c7d176ee33a69b60056c54f17cea7a06ed..HEAD` printed nothing, because HEAD is the base `85bfd4c7d`. The range has no hunks, so no change is unrequested scope.

**Decisions and the changes that build them:**
- **Goal point 1, grant the parent lock in queue order:** no change builds it. The `Added after Discussion` entry overrides it: the lock already granted in queue order, and the run lands no code. No change is needed, so this is no finding.
- **Goal point 2, a test that queues two waiters and shows the order:** no change builds it. The added entry overrides it too: `TestTryAcquire_GrantsWaitersInTicketOrderSkippingDeadOnes` already covers the order (`internal/parentlock/store_test.go:98-138`). No change is needed, so this is no finding.
- **Goal point 3, confirm the cause from the logs and name it in the change:** no code change is involved. It is carried by the change description `_lym/landing/summary.md`, whose `## Evidence` section names the log evidence the added entry asks for. Judging that evidence belongs to the handler, outside this lens.
- **The `Added after Discussion` entry, "No bug fixed: the parent lock grants in queue order":** the empty range builds it. The entry says the run lands no code, and the range carries none. Its stop-report requirement is met by `_lym/landing/summary.md` lines 1-5, which say the change is empty and why.

**Findings:** none.

**Tool calls:** none. The inherited context already held the empty range, the decision record and the change description.

**Throwaway repositories created:** none.
