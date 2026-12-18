```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with concrete inputs.

**Cases run**

- `tierFlagValue.Set`:
  - "tier2" gives 2, which is correct.
  - " tier3 " is trimmed and gives 3, which is correct.
  - "tier" leaves an empty word, `Atoi` fails and the call is refused, which is correct.
  - "three" is refused with the new message, which is correct.
  - "tier-1" gives -1. That matches what "-1" already gave before the diff, so it is not a regression.
- `tierNumberRefusal("three")`: the text matches the `cli_test.go` row. Correct.
- `carriedLine` with empty logs: it prints "reuses the earlier pass of this tree; way forward…" without a ", run" tail. With one log it names the log. Correct.
- `reportCarried`: it now prints the line even when `reusedFrom` is empty. Correct.
- `farmSkipTally.line()`:
  - With 0 skipped it returns "". Correct.
  - With 1 skipped and 0 unrun it says "1 test … every one of them ran". Correct, though the wording reads oddly for a single test.
  - With 3 skipped and 2 unrun it gives the "2 of them did not run" form. Correct.
- `callFailures.addRun`: it adds the tally for a passing, failed, blocked or halted end. Correct for the ends that carry a tally (see finding 1).
- `printClosing`: the failed-runs line comes first, then the skip line. On the halt path it runs before the budget line. Correct.
- `runFarm`:
  - A refusal returns before `farmSkipped` is set, so the tally is 0 and nothing ran. Correct.
  - Fallback returns `runEnd` with no tally, and nothing ran. Correct.
  - A pass with movable skips:
    - `farmSkipped` is N and `runSkippedHere` succeeds, so `toolSkipsHere` is true and unrun is `min(len(again.toolSkips), N)`. Mostly correct; see finding 2.
    - If `runSkippedHere` cannot start, `toolSkips` stays the farm's, `toolSkipsHere` is false and Host is set, so unrun is N. Correct.
  - A pass on upkeep with no `--host`: unrun is N. Correct.
  - A failed farm attempt: the tally is N skipped and N unrun. Correct.
  - `failOnCarriedToolSkips` failing the pass: unrun is N. Correct.
  - The budget re-run: `checkBudget`/`budgetRerun` keep `toolSkips` and `farmSkipped`. Correct.
  - The peer rerun (`after != nil`) counts the peer attempt's skips alone, and the first attempt's record is already written. Acceptable.
- `rerunAfterFarm`:
  - Slot acquire fails: wrong (finding 1).
  - Build fails: wrong (finding 1).
  - Attempt runs: the tally is computed against this machine's own skips. Wrong for a mismatched set (finding 2).
- `tierResult.farmSkipTally`:
  - A plain local run (`farmSkipped` 0) gives 0/0. Correct.
  - A farm run with `toolSkipsHere` false gives N/N. Correct.
  - A local whole-tier rerun: wrong (finding 2).

**Findings**

1. **MEDIUM, design.** At `internal/gatecli/farmroute.go:867-887`, the local whole-tier rerun drops the farm's skips from the closing count when it cannot run.
   - When `acquireSlot` fails, it returns `runEnd{code, halt: true}` with no `farmSkips`.
   - When `runBuild` fails, it calls `e.report(run, result, wait)` on the build result, whose `farmSkipped` is 0.
   - In both cases the tests the farm skipped ran on neither machine, but the closing line leaves them out or does not print at all.
   - Evidence: `farmroute.go:870-871` and `882-886`. `farmSkipped` is set only at `:893`, after those returns.

2. **MEDIUM, design.** At `internal/gatecli/farmroute.go:836-841` (`farmSkipTally`), unrun counts this machine's skips, not the farm's skipped tests that did not run here.
   - When `toolSkipsHere` is set or Host is "", unrun becomes `min(len(r.toolSkips), r.farmSkipped)`. But `r.toolSkips` holds every tool skip of the local run.
   - Example: the farm skips 2 tests for missing `uv`, and the whole-tier rerun here runs both. Another test skips here for a missing capability the farm had. The line then says "1 of them did not run on this machine either, so this call's verdict does not cover them", which is false.
   - The same overlap arises in `runSkippedHere` (`:807`): a moved top-level test's subtests can skip here for another reason.
   - So the count is not of the farm's skips alone. It needs the intersection of the local skips with the farm's skipped set, by package and test.
   - Evidence: `farmroute.go:838-839`, `:893` and `:807`.

**Tool calls**

- Read `internal/gatecli/tiers.go` `listedTiers` (`sed`) to check whether `--tier` values are checked for negatives after parsing. The context did not show that.

No throwaway repositories were created.
