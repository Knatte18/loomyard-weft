```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, I looked for the test row that fails if that behaviour breaks.

**Per behaviour, the test that pins it**

1. **Giving up after the 10 s absent bound when the places file has no parent entry, then anchoring on the current desktop.** Pinned by `TestFlow_Place/NoParentEntryFallsBackWithinTheAbsentBound` (`internal/kwinplace/flow_test.go:684-698`). Under `next` from d1 it checks: exact sleeps 1s, 2s, 4s, 3s; target d2; no home. On the merge base the wait runs to 180 s, so the exact sleeps fail.
2. **Capping the poll sleep at what is left of the absent bound.** Pinned by the final 3s in the same row (`flow_test.go:694`).
3. **Stopping the absent bound once an entry exists, so the wait runs on toward the parent bound.** Pinned by `TestFlow_Place/AParentRecordedLateIsWaitedForPastTheAbsentBound` (`flow_test.go:718-734`). The entry appears at 1 s and settles at 16 s; the test asserts exactly 16 s elapsed and target d3. Applying the absent bound to a found entry would stop the wait at 10 s and fail it.
4. **The give-up moving `parentDeadline` to now, so the placement does not wait again** (`flow.go:173`). Pinned by row 1's exact sleeps. Without the move, `placeLocked` would return `waitAgain` and a fresh 10 s `awaitParent` round would repeat until 180 s.
5. **The Info line when the wait starts, and the Warn line with the reason when it gives up** (`flow.go:168-172`). Pinned by `TestFlow_PlaceLogsWhyItGaveUpOnTheParent` (`flow_test.go:24-54`), both rows.
6. **The two give-up reasons** (`parentwait.go:46,51`):
   - no entry within the absent bound: pinned by row `NoParentEntry` (`flow_test.go:33`);
   - parent bound passed: pinned by row `AnUnsettledParent` (`flow_test.go:34`).
7. **`awaitParent` returning the context error, checked before the deadline** (`parentwait.go:41-43`). Pinned through `Place` by the `parent` case of `TestFlow_Place/ACancelDuringAWaitSettlesAndSkipsTheCommand` (`flow_test.go:504-521`): it expects `context.Canceled`, one sleep, no apply and no after-place call.
8. **No give-up Warn and no deadline move when the context ended** (the `&& ctx.Err() == nil` in `flow.go:170`). No row pins this. The cancel test checks the error and side effects but never the logs, and the logging test never cancels.
9. **Skipping a further parent wait when the loop returns after `parentDeadline` has passed** (the `f.now().Before(parentDeadline)` part of `flow.go:164`). No row pins this. `placeLocked` returns `waitAgain` only before the deadline (`flow.go:264`), and the fake clock moves only on sleeps, queries and acquires. So no row returns to the loop once the deadline has passed:
   - `EveryReturnSharesOneParentBound` (`flow_test.go:664-682`) ends with now equal to the deadline inside `placeLocked`;
   - row 1 ends through the moved deadline instead.
10. **The assertions of the removed `NoParentEntryFallsBackToTheCurrentDesktop`.** They all still hold elsewhere:
    - The backoff sequence and the reset after a file change are in `AnUnsettledParentIsPolledWithBackoff` (`flow_test.go:700-716`), now with an unsettled entry.
    - The `same`-mode fallback to the current desktop d2 is in that same row (`flow_test.go:711`).
    - "No home after a fallback" is in `NoParentEntryFallsBackWithinTheAbsentBound` (`flow_test.go:691-693`) and `EveryReturnSharesOneParentBound` (`flow_test.go:679-681`).
11. **Test economy of `TestFlow_PlaceLogsWhyItGaveUpOnTheParent`.** No other test checks the log lines, so it duplicates nothing. It is a separate non-parallel test because it captures the process-wide logger, which the parallel `TestFlow_Place` subtests cannot do. Its assertions are the behaviour the board entry asks for (a logged reason when the child gives up), not static stencil or doc prose.

**Findings**

- **LOW, design** — `internal/kwinplace/flow.go:170`. No test checks that a context ending during the parent wait logs no "gave up waiting" Warn and leaves `parentDeadline` as it was. Evidence: the cancel test at `flow_test.go:504-521` asserts no logs, and the logging test at `flow_test.go:24-54` never cancels. Fix: add a log-capture row that cancels during the parent wait and asserts the give-up line is absent.
- **LOW, design** — `internal/kwinplace/flow.go:164`. No row drives the loop back to the top after `parentDeadline` has passed, so nothing pins the guard against a further wait. Evidence: `flow.go:264` returns `waitAgain` only before the deadline, and the harness clock (`flow_test.go:180-187`) never moves between that check and the next pass through the loop. Fix: add a row where the lock acquire or locked query moves the clock past the deadline after `placeLocked` asks to wait again, asserting no second "waiting" line or sleep. If the guard proves unreachable, it is the correctness lens's to judge.

Tool calls: none; everything needed was already in context.
