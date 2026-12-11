```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. Trace each change in the diff to the Goal points of the decision record, which has no plan and no `Added after Discussion` entries.

**Decisions (Goal points, `_lym/discussion/decision-record.md:3-9`):**
- G1: a failed save after the tick that read the turn end must not lose the usage limit. The next tick must read the turn end again, so `UsageLimitAt` is recorded and the hold and wake work (lines 4–6).
- G2: the fix is one line: the cursor moves only after the save succeeds (line 8).
- The record has no `Added after Discussion` entries.

**Changes:**
- C1: `watcher.go` drops `w.cursor = next` before the in-memory commit (diff lines 9–10) and adds it after the `readingChanged` save (diff line 28). Traces to G2, and through it to G1.
- C2: `watcher.go` rewrites the comment above the in-memory commit (diff line 11) to say the cursor waits for the save. C1 forces it, because the old comment described the cursor assignment it sat above.
- C3: `watcher.go` changes the comment above `restartOnTurnEnd` (diff lines 19–20) to add "its cursor included" and to say "is kept" where it said "is saved after it". C1 forces it: the restart path now returns before the cursor moves, which the comment records.
- C4: `watcher_usagelimit_test.go` adds `TestWatcher_UsageLimitSurvivesAFailedSaveOfTheTickThatReadIt` and the `permkit` import (diff lines 40, 48–67). C1 forces it as the regression test for the fixed bug, and it pins G1's outcome: the limit is recorded and the orch is held.

**Per decision:**
- G1: C1 builds it and C4 tests it.
- G2: C1 builds it. It is one moved line; the two comment edits come with it.

Every change traces to a decision or is forced by one, and every decision has a change that builds it.

Findings: none.

Tool calls: none. I created no throwaway repository.
