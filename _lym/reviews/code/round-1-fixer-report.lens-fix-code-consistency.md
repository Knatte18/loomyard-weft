```yaml
lens: fix-code-consistency
outcome: reported
```

Task: I checked that the fix change set agrees with its siblings, and reran each set-premised finding's search.

**Unchecked sets:**
- F5/F6/F10: I saw `internal/dobbyengine/doc.go` only through grep-matched lines (663, 668), not the whole squash passage, because I ran out of calls.
- F1: I did not search the range again for other narrow engine tests.

**Findings:**

1. **LOW: the `Bolt.Squash` doc comment is stale after F4** (`internal/fabricengine/boltsquash.go`, above `func (b *Bolt) Squash`).
   - It says "The result's error names the way forward of every outcome but a squash and a branch with nothing to fold; a pushed squash whose closing pull failed returns that failure beside its outcome."
   - F4's `boltSquashUnrealignedError` now gives that squashed outcome a way forward ("the next board pull realigns it"), so the "every outcome but a squash" exclusion no longer holds.
   - The twin comment on `BoltSquashEnd.Err` in fabriccore is still accurate.

2. **LOW: F4's new message promises more than the code holds in one case** (`internal/fabriccore/boltsquash.go`, `boltSquashUnrealignedError`).
   - "the next board pull realigns it" is false when the read tip's day was folded and the board gained a commit before the closing pull.
   - `RealignVerdict` then keeps the ordinary replay: its own doc says "a head past a tip whose day origin folded has no twin to replay onto".
   - This is the same case as F8, which the parent holds, so the parent's ruling on F8 bears on this wording.

**No other disagreement found:**
- **F2:** the other test edits in the range that I read, `gitrepoboundary_test.go` and `firstparentreads_integration_test.go`, add entries or strengthen assertions. The trailers name existing tests.
- **F6/F10:** no other squash outcome or `OutcomeDay` comment matched with the old wording.
- **F7:** the header of `PATTERN-bolt-squash.md` and the index in `PATTERN.md` don't claim a refusal.
- **F11:** `housekeeping.go` and both `PATTERN-fabric-boundary.md` bullets agree.
- **F1:** my search found no reference to the removed test name.

**Tool calls:** I created no throwaway repository.
1. Grep for squash day and outcome wording (F6/F10): my context held only the files already opened.
2. Grep for reflog expiry wording (F11): the sibling docs were not in my context.
3. Grep for closing-pull, refusal and removed-test-name wording (F4, F7, F1): the output was too large to read because it included `docs/research`.
4. Diff of removed lines in the range's test files (F2): the range diff was not in my context.
5. The call 3 grep again, excluding `docs/research`: needed for the same reason as call 3.
6. Diff of `gitrepoboundary_test.go` and `firstparentreads_integration_test.go` (F2): neither file was in my context.
