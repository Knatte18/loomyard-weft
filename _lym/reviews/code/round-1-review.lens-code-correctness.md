```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each function and branch the diff adds or changes through concrete inputs.

**Cases run**
- `releaseUnparkedRaddleParts`, empty `loaded` (a write that only creates entries): `existed` is false for every task, so nothing is released and no error comes back. Correct.
- `releaseUnparkedRaddleParts`, zero-value `RaddleStore{}` with `storeErr` nil (no raddle root): `Holds` returns false, so the task is skipped. Correct.
- `releaseUnparkedRaddleParts`, project park cleared over a filed draft part: it is released, `Status` is nil, the slug is appended. `applyDraftRule` skips it, `stampReleases` stamps it (draft→queued), and `checkParkedReleases` passes because `after` holds no park. Correct.
- `releaseUnparkedRaddleParts`, the part's own park still set while the project park lifts: `afterParks.Of` returns the part's own slug, so the part is skipped. Correct.
- `releaseUnparkedRaddleParts`, project field cleared on a part under a parked project, or the parked project removed: `Of` on `after` finds no park, so the part is released. Correct as the rule is written.
- `releaseUnparkedRaddleParts`, same write sets the part to draft and lifts its park: `isDraft(before)` is false, so it is skipped. Correct.
- `releaseUnparkedRaddleParts`, `storeErr` non-nil and the lift is over a hand-made draft: refused, `storeErr` wrapped, nothing saved, since `fn`'s changes live only in memory. That matches the doc. Correct.
- `releaseUnparkedRaddleParts`, beam-shape filing whose part stands under a park when filed and whose park lifts before step 4's `CreateBeam`: the part is released before its beam exists. **Wrong**, finding 1.
- `releaseUnparkedRaddleParts`, a filed part released at filing, later set back to draft by hand, then parked, then unparked: it is released again. **Wrong**, finding 2.
- `releaseUnparkedRaddleParts`, a part renamed in the same write (`renameSlug(loaded, …)` runs first) or in an earlier one: `Holds(newSlug)` misses `Filed`, so the part stays draft. Consistent with the filter in `offerDrafts`, which then offers it to the orch, so it is not lost. Correct.
- `boardCriticalSectionRollingBack` ordering: `unparked` is appended to `released` before `applyDraftRule`. For a promoted or `raddleFiled` result, `released` is replaced first and then appended to, and nothing is lost. Correct.
- `raddleFiledNotice` string change: only text changed. Correct.

**Findings**

1. BLOCKING · design · `internal/boardengine/raddlefile.go:244`
   - **Summary:** Lifting a park releases a beam-shape part before Raddle-File step 4 has made its project a beam, which breaks the rule that no part starts under the parent before its beam exists.
   - **Evidence:** `FileRaddle` with `ReleaseParts` false writes `Filed` to the store at `raddlefile.go:156-162` and `:373`. `releaseUnparkedRaddleParts` checks only draft, park and the store's `Filed` list (`:253-268`), never whether the filing still holds the part for its beam. The window stays open indefinitely when `CreateBeam` halts (`loomshed/raddlefile.go:563-565`). The stated invariant is at `loomshed/raddlefile.go:134`.
   - **Fix direction:** Skip a part whose store entry's project is not yet a beam (`Task.Beam`, `task.go:70`) while the filing still holds the parts for the beam. That state is not in the store today, so it needs a marker or a shape check.

2. MEDIUM · design · `internal/boardengine/raddlefile.go:253-268`
   - **Summary:** The selection releases any draft the store lists as filed whose park lifts, including a filed part someone deliberately set back to draft after its release and parked later. The Goal asks only for parts the filing left draft because of a park.
   - **Evidence:** Nothing in the condition ties the draft to the filing. `loomshed/raddlefile.go:559-560` shows the rest of the code respects a hand set-back ("a retry releases no task set back to draft since").

I made no tool calls and created no throwaway repositories.
