```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out (F17, F18, F20, and the part of F19 it took over).

**Findings**

1. **MEDIUM**: D6, the new full-since rule (F18's proposal).
   - **Changed text:** "On a triage tick it also puts in the held set every unseen bug note created before the full-since time"
   - **Summary:** If the prime leaves `full` for a short while, unlisted bug notes that were filed under `full` before the dip are held for good, and they never get automatic triage.
   - **Case:**
     - The prime sits at `full`.
     - At 10:00 a bug note is filed under a `full` chain. No `[dobby triage]` line has listed it yet, because lines post only after an interval's intake or listing, or when a note comes due. So the note is unseen.
     - At 10:20 the operator sets the prime to `true`, and at 10:25 sets it back to `full`.
     - The 10:25 tick reads `full` after a recorded lower level, so 10:25 becomes the full-since time. The 10:00 note is unseen and was created before 10:25, so it goes into the held set.
     - D6 says "A held note is never listed and never comes due". Before the fix this note was a bug note on the last tick, so the old rule did not hold it, and it would have been listed.
   - **Evidence:** D6's rationale says the held set exists to keep "a backlog from turning into tasks when `full` is switched on", meaning notes filed while the prime was below `full`. A note filed under `full` is not that backlog.
   - **Possible narrowing:**
     - Also record the time the prime last left `full`.
     - On re-entry, hold only unseen bug notes created after that time and before the full-since time.
     - With no recorded level, hold every unseen bug note created before the full-since time.

2. **LOW**: D8, the new commit-in-hold sentences (F20's proposal).
   - **Changed text:** "and commits its own line before it releases that lock" and "No event line stays uncommitted past the lock hold that wrote it, bar a failed commit"
   - **Summary:** The rule ignores a board running with git off (`BOARD_SKIP_GIT`). There, every line stays uncommitted, and the plan writer could make the write section commit anyway.
   - **Evidence:**
     - `internal/boardengine/board.go:221` (`if !b.skipGit`) and `writePushed`'s `SkipGit` branch at `board.go:303` show that board writes commit nothing with git off.
     - The new sentences allow only "a failed commit" as an exception.

No other case found:
- **F17's ordering** is sound. If the verdict write fails, nothing is printed and nothing is written. If the board write fails after the verdict write succeeded, the record holds a stricter verdict, which errs safe.
- **F19's push-side appends:**
  - A replay of an event-only commit merges by line id, so it reports no loss and starts no loop.
  - In `syncBoard`, the append happens after `Bolt.Push` returns. By then `retryBoltPush` has released the board write lock, so the bounded wait does not stall on its own hold.

Further tool calls: none. Throwaway repositories created: none.
