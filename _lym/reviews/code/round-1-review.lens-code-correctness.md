```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes through one concrete case, including the failure paths.

**Functions, branches and the case run for each**

1. `Finalize.recordLanding` early return (`internal/landingshed/finalize.go:1039`)
   - Case: `RecordLanding` and `RecordLandedSize` nil, `KeptDir` empty. It returns. Correct.
   - Case: only `KeptDir` set, landing empty. It copies the description, skips both seams and returns. Correct.
2. `recordLanding` with a non-nil `headErr` (`finalize.go:1042`): it logs at Warn and returns, so nothing is kept and nothing is recorded. Correct and matches the doc comment.
3. `recordLanding` with an empty diff (`finalize.go:1046-1053`)
   - Case: `ChangedPaths` returns `[]`. `emptyDiff` is true, so `keepDescription` runs and then `RecordLanding(commit, true)` runs. Correct.
   - `landedDiffEmpty` is now called once instead of only inside the `RecordLanding` branch. With only `RecordLandedSize` wired it now also calls `ChangedPaths` and may log its Warn. This is harmless.
4. `recordLanding` with an empty `base`: from `landHeld` with `own=false` (`finalize_queue.go:186-189`), or when the batch path's `FirstParent` read fails (`finalize_batch.go:943-947`). `landedDiffEmpty` returns false, so nothing is kept and the landing is recorded as not empty. The two agree.
5. Ordering of the copy against the records commit.
   - LandLocally path: `recordLanding` (`finalize.go:749`), then `pushParent`, then `writeIndexRow`, then `LandLocally`, `recordHeldLanding` and `commitRunStatus` (`landingdeps.go:1169`). `commitRunStatus` stages `KeptDirRel()` because the kept directory holds a file (`landingdeps.go:1096-1098`); the landing record `settleLanding` wrote is already there. The copy is staged. Correct.
   - PushSkipped path, or a nil `LandLocally`: `pushRecords` calls `CommitStatus`, which is the same `commitRunStatus`. Staged. Correct.
   - Queue path (`landHeld`) and batch path: both call `recordLanding` before `pushParent`. Covered.
6. Resumed Finalize after the parent-side merge: it goes through `landHeld` and calls `recordLanding` again with `commit^1`. The copy is rewritten idempotently because `KeepDescription` replaces the earlier file. Correct.
7. `Finalize.keepDescription` (`landingrecord.go:23-34`)
   - Case: `KeptDir` empty. It returns. Correct.
   - Case: `DescriptionPath` missing or empty. `os.ReadFile` errors, the error is logged at Warn and no file is written. The verdict is unchanged, as documented. See finding 1 for what happens downstream.
   - Case: `state.WriteFile` fails. The error is wrapped by `KeepDescription` and logged. Correct.
8. `shedrun.KeepDescription` and `KeptDescriptionRel` (`kept.go:27-40`)
   - `KeptDescriptionRel()` gives `_lym/kept/description.md`, slash-separated. Correct.
   - The lock comes from `TrackedFileLockPath(file, ".lock")`, the same form as `KeepLandingReport` (`kept.go:80`) and the landing record (`landing.go:97`). It sits outside the tracked directory. Correct.
9. `battencli` `dobbyRunViews` (`dobbyreads.go:426-429`)
   - Case: the landed-commit record has `EmptyDiff=true` but no copy was written: a failed read of the description, a failed write, an empty `KeptDir`, or a record from a binary older than this change. `KeptDescription` is still set, and the notice names a file that does not exist. Not correct; see finding 1.
10. `rememberRuns`, new `run.Landed && run.EmptyLanding` case (`landnotice.go:154-156`)
    - Case: remembered ahead of Land, beam.land_notice read off, then listed landed and empty. The line is owed with class hand-back. After a successful post, `dropLandNotice` deletes the memory; on the next tick the run is not remembered, so it hits `continue` (`:142`) and nothing is re-owed. Correct.
    - Case: first seen past Land. It is not remembered, so it gets no line. Correct.
    - Case: never read. The empty-landing case is checked ahead of `!note.read()`, so the line goes. Correct and intended.
    - Case: a motif run that is also empty. The Sketch case wins. Acceptable.
    - Case: a failed post. The line stays owed. Correct.
11. Send site, `settleLandNotices` and `batchEvent` (`landnotice.go:191`; `reportflush.go:72`): `BatchableClasses()` holds run-notice, landing and lym-settle (`hubevents/event.go:105`). Hand-back is not among them, so the line is never batched. Correct.
12. `landNoticeLine` with an empty landing (`landnotice.go:239-244`)
    - Case: `KeptDescription` empty. The old text is unchanged. Correct.
    - Case: `KeptDescription` set. The kept-path suffix is appended. Correct.
    - Case: `EmptyLanding` with an empty `LandingCommit`. The "commit unknown" branch runs first, so the suffix is dropped. This is unreachable in practice, because `RecordLanding` always passes a non-empty commit.

**Findings**

1. **LOW**, class `design`, at `internal/battencli/dobbyreads.go:427-429`.
   - Summary: `KeptDescription` is set from the landed-commit record's `EmptyDiff` flag, not from whether the copy exists. When `keepDescription` fails or is skipped, the empty-landing line still tells the orch the description "is kept in the run's records as `_lym/kept/description.md`". Those cases are a missing or unreadable `DescriptionPath`, a failed write, an empty `KeptDir`, or a landed record an older binary wrote.
   - Evidence: `internal/landingshed/landingrecord.go:23-34`, where a failed copy is only logged and `RecordLanding` still runs with `emptyDiff=true` (`internal/landingshed/finalize.go:1046-1053`).

No throwaway repositories created.

Tool calls:
- `grep BatchableClasses` in `internal/hubevents`: to confirm that hand-back is not batchable at the send site. My context had `deliversBatchedAt` but not the class list.
