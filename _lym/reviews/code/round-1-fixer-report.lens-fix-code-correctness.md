```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the changed code for correctness through the fix-code-correctness lens. I found one MEDIUM finding.

**Findings**

1. **MEDIUM** — `internal/dobbyengine/stopstall.go`, `readStopStall` (the `return nil, stamped` returns).
   - **Summary:** a failed read on a stamped halt now returns `nil, true`, which drops a recorded arbiter stall's memory and re-chases and re-posts it after recovery.
   - **Evidence, from `severeRun` in `severe.go` (lines 270-282):**
     - `readRunStall` returns `ok` true with a nil stall, so `severeRun` builds `next.Stalls` without the recorded arbiter stall. A false `ok` would have made it return `recorded` unchanged.
     - `openPosts` then drops that stall's post. The stall is gone, its key is not `haltKey`, and a stalled-halt post key is never `haltKey`.
     - The case that hits this: a halt stamped `orch` with an orphaned attempt makes an arbiter stall, which `readRunStall` prefers over the halt stall.
       - If that stall was chased or posted under full autonomy, and `Arbiters` or `ArbiterLive` then fails for one tick, its chase and post history is erased.
       - That same tick starts the orch-halt stall instead, with `Since` = `child.Modified`. It is typically already past `chaseAfter`, so it is chased at once.
       - Once the read recovers, the arbiter stall is created fresh, because the recorded one is gone. It is chased again after the grace and, under full, posted again.
     - Before the fix, `ok` false kept the recorded memory. No new test covers a recorded stall surviving a failed read.
   - **Why it matters:** this is a regression on a transient failure. It is not an intended consequence of the review's F2 fix, whose text says to return `nil, stamped`. The code does what F2 proposed, but F2's premise (only the halt chase and the operator post suppressed) missed recorded stalls.
   - **Possible alternative:** keep `ok` false when `recorded` already holds an arbiter or unsettled stall for the run, and otherwise return `nil, true`. I did not verify that this fits.

**Checked, no findings**

- `ArbiterStrandLive`: for a batten run the slug becomes `""`, which matches the prime's two-segment `ly:arbiter` strands. The task-worktree path is unchanged.
- The `LiveStrandsOf` test row fails with the defect in place, as the fixer's red-check showed.
- `settlingLive`, with the restructured `!ok` and `settling` branches:
  - an unstamped halt still gets `ok` false on a failure;
  - a stamped halt that is not orphaned still returns `nil, true` before any lock read.
- The key with `LastRepeats` matches every updated test literal. `LastRepeats` is set for both a child and a batten run (`run.LastRepeats`).
- The added tests use only states the writers produce. The `TestBattenRunHalt` "no status" row returns none because `found` is false. The `TestArbiterAttempts_BattenRun` "none" row now wants the empty slice that `make` returns.
- The caller of `readStopStall`, `readRunStall`, treats `nil, true` as no stop stall and falls through to the halt, driver or default cases.

**Tool calls**
- Read `internal/dobbyengine/severe.go` lines 195-345: to see how `severeRun` handles a nil stall with `ok` true. My context only had lines 130-160 and 345-560 of that file.

I created no throwaway repositories.
