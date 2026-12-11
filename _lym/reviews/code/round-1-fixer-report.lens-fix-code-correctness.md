Task: check the correctness of the fix code under the fix-code-correctness lens.

**Findings**

1. LOW, `failReflection` in `internal/dobbyengine/reflect.go`: the retry-state fallback is untested.
   - The new branch for `UpdateJSON` returning `state.ErrDecode` calls `count(FrictionRetry{}, false)`, then `WriteJSON`, and has no test.
   - `AnUndecodableRecordOrRetryStateReadsAsAbsent` only corrupts the retry file for the start path in `prepareReflection`.
   - Traced by hand, the branch gives `Failures` 1 and `NextStart` = now + backoff, which is correct.
   - If the branch were removed, a corrupt retry file would block the deadline settle on every tick.
   - The rubric excludes a missing test for a single branch unless the break corrupts run state or loses data. The break here only stalls a settle, so this is below the bar and I raise it as LOW only.

2. LOW, `failReflection` order: one failure can be counted twice.
   - The retry count is now written before `stopReflectionStrand` and `clearReflection`.
   - If `clearReflection` fails, the next tick settles the same record again and counts a second failure.
   - The review's F3 fix asked for this order, so it is a consequence of the accepted fix. The effect is a longer backoff, with no data lost.

**Traced, no defect found**
- A `Config` error in `failReflection` logs a warning and sets the timeout to `reflectionBackoffCap`. `reflectionBackoff(cap, n)` then returns the cap, so the next start waits a day, as the new test expects.
- `TimeoutMin` 0 in `failReflection` becomes one minute. The existing deadline test is unchanged, since 30 minutes is above the floor.
- `prepareReflection` with `TimeoutMin` below 1 returns `nil, nil` before it reads the retry state or copies any notes.
- In the `dobbyagents.go` seam, a zero `friction.timeout_min` loads the shuttle config and uses its `RunTimeoutMin`. A shuttle load error propagates, so `prepareReflection` returns it and `failReflection` logs it and uses the day wait.
- A shuttle `RunTimeoutMin` of 0 gives `TimeoutMin` 0, which starts no reflection. This is silent, and I judge it acceptable.
- `readReflection` returns the zero record on `ErrDecode`, so `reflectUnderLock` goes to `prepareReflection`, which overwrites the record. Callers in tests and `startReflectionAgent` are unaffected, since `startReflectionAgent` updates the record through `UpdateJSON`.
- The red-checks held for `AZeroTimeoutStartsNothing`, the settings-load test and the undecodable-state test. All three failed with their code broken, and the `git diff` was empty after the restore.
- The spec test's Skills/Requires assertion also failed with `spec.go` broken. The no-parent "Your parent is" assertion was not red-checked.

**Tool calls:** none made. The context already held every file I needed.

No throwaway repositories created.
