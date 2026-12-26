```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over commit `717dad672`, traced by reading the code. I ran no test.

**List: each function or branch, the case I ran, and the result**

1. **`queueHub.deps`, `FinalizeFixAttempts = 0`, failing gate, no attempt record:** correct.
   - `holdsFixerChange` is false, so the culprit leads and is bisected. `failAsCulprit` then merges the base and records the failure.
   - `rec.Spent (0) >= 0` holds at `finalize_batch.go:595`, so `endSpent` returns a `LandingStopPrefix` halt.
   - `runFixer` is never reached. The gate-alone path does the same through `finalize.go:1047-1054`.
   - `finalize()` already leaves this field at 0, so the assignment only makes the value explicit.
2. **`queueHub.deps`, passing gate, cap 0 (every other phase):** correct.
   - The branch `passed && (FixReview == "" || spent)` calls `judgeFixerChange`, which returns nil for an empty `Baseline` (`finalize_judge.go:62`).
   - This is the same path as with cap 1.
3. **`queueHub.deps`, `FixerSeats` nil, `Fixer` empty, `FixerTimeoutMin` 0:** correct.
   - `NewFinalize` checks none of them.
   - They are used only in fixer, fix review and realign sessions. With cap 0 and no `Baseline`, neither a fixer nor a fix review starts, so there is no nil call.
4. **Cap 0 as a config value:** production config refuses it (`config.go:292`, values below 1). The test sets the struct directly, so the loader is not involved. The branch it takes is the same `Spent >= cap` branch production takes once its turns are spent. Not a defect.
5. **Culprit phase, gate-run count:** correct.
   - The chain is culprit then waiting. The whole chain fails, then `next()` gives (0+2)/2 = 1, so prefix 1 is gated and fails. The bisection ends there.
   - The gate log holds a tier summary but names no failed test, so I expect no rerun or probe line. That gives two detached lines.
6. **Culprit phase, gate record absent, empty or short:** correct. `recordedLines` returns nil or one line, and `len(lines) != 2` is fatal before `lines[1]` is read.
7. **`first` from `lines[1]`:** correct. The line is `<sha> detached`, and `Cut` gives the SHA. If production recorded the whole-chain run's log instead, that log would hold only the tip's SHA, and the `Contains(log, first)` check would fail.
8. **`base` from `first^1`:** correct.
   - The first chain commit is built on the parent head, so its first parent is the chain base, whether it is a squash or a true merge.
   - A merge record naming another tip fails the comparison.
   - A chain wrongly built on the parent tip from before the sync also fails: the lock-free merge already brought that tip in, so the merge is up to date and `MergeCommit` is empty, not the task head.
   - A failing `rev-parse` is reported through the `gitkit` helper.
9. **Nothing landed, and outcomes:** correct. `passing == 0` skips `landPrefix`, culprit gets `failed`, and waiting keeps no outcome.
10. **State left for later phases:** correct. `endSpent` writes only culprit's own attempt record, and no later phase runs culprit. `clearQueue` removes the entries.

**Findings:** none.

**Tool calls: 1**
- One grep over `internal/landingshed` for `Config.Fixer` and `FixerSeats` uses, and for the bodies of `holdsFixerChange`, `returningFromFixer`, `judgeFixerChange`, `keepOutOfBatches` and `NewFinalize`. My context had their call sites but not their bodies.

I created no throwaway repository.
