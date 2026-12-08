```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check that the code this round's fixes changed is correct (fix-code-correctness lens).

no findings

I traced each changed branch with concrete inputs:

- **`DobbyParents.Of` (F1):**
  - When `ReadOriginFor` fails, the error is wrapped with `%w`. So `errors.Is(err, lymcwd.ErrInvalidAnchor)` in `battenRunsWhere` and `HubSlots` still matches, and nothing is cached.
  - When `ParentOf` fails, its error is returned and nothing is cached.
  - When no record exists at the first read but one exists at the second, the answer is the record's but is cached only as board-decided, so the next `ForgetBoardAnswers` drops it.
  - `ParentOf`'s results are the same as before the fold. `go vet` over the changed packages passed, so no caller of the removed `ParentOfRecorded` remains.
- **`firstPassExited` (F3):** exit 82 with no status file now hits the no-refusal case, so it records no refusal, sends no notice and sets no backoff. Exit 82 with a status file still goes through `claimed` to `passExited`, as before.
- **Tests:** both added tests failed with their defect in place.
  - The F2 test failed when the `ForgetBoardAnswers` call was removed: `parent of m ... = "warp-bare"; want b`.
  - The F3 `DriverLive` row failed when the new case was reverted: `notices, passes = 1, 1` and `refusal = "refused"`.

I made no further tool calls and created no throwaway repository.
