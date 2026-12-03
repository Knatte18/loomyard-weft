```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, find the test that pins it, and flag any narrow tests that one broad test could hold.

**Critical behaviours and the tests that pin them**

1. **A busy update probe is started again until its binary is free, with no cap on the number of starts.** This is the bug fix in `internal/farmserve/update.go:456-476`.
   - Pinned by `TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts` (`internal/farmserve/update_integration_linux_test.go:193-264`).
   - The test holds the writer open through five refused starts and closes it only inside the fifth `After` call (lines 233-246).
   - The old code stopped at `attempt == probeBusyAttempts` (5), so it called `After` only four times. `released` would never fire, and `awaited` would fail at line 251. The test therefore fails on a count-bounded retry.
   - It also checks the waits double from 100 ms to a one-second ceiling: `want` at line 250 is a literal, not derived from the code.
2. **An update whose probe passes after busy starts still reaches the swap, and the caller is closed once the refusal lifts.** Pinned by the same test, lines 254-263.
3. **With `LYM_FARM_TEST_WAIT` unset or invalid, the listener drain, the pair's drain wait and the server dial backoff keep their production values.** No test pins this. It is not critical: a break changes how often a wait wakes, and lands no wrong code, loses no data and corrupts no record. So it is no finding.
4. **`DrainWait`, `-test-backoff` and the pair's test wait shorten the waits.** These are test-only seams. The gatecli farm flows exercise them through `farmWaitEnv` and `-test-backoff` (`farmrun_integration_linux_test.go:197, 218, 268-272, 563`; `farm_integration_linux_test.go:274`). They are not critical behaviours and need no test of their own.

**Narrow tests and test economy**

- The diff adds no new test function, so there are no narrow tests to merge.
- The farmserve test's assertion is tightened, from one wait to five exact waits. No limit is widened, so there is no loosened-check finding.

**Findings:** none.

Outside my lens, for the handler: after the fifth start, the test still depends on time. Once the writer closes, any further busy starts use real `time.After`, up to 1 s apart, and `awaited` gives the next step only `awaitDeadline` (10 s, `internal/farmserve/update_test.go:27`). The test passes only if any forked child that still holds the binary lets go within that window.

Tool calls: none.
