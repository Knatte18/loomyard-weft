```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes with concrete inputs, including boundary and failure cases.

## Cases run

1. **`releaseReplayedRaddleParts`, store readable, park lifted by the commit (origin pass).** Correct. Inputs: origin has p1 and c drafted under a park, the commit lifts it, and the store files p1. The origin pass sets p1's status to nil and leaves c a draft because the store does not file c. The commit pass sees p1 no longer a draft and skips it, so no slug is released twice. p1 gets the stamp `entryTime(now)`.
2. **Same function, filing in the commit under a park origin lifted (commit pass).** Correct. In the origin pass p1 and p2 do not exist yet and are skipped. In the commit pass `proj` is parked in the commit and unparked in `after` because origin's side is kept, so both parts are released and stamped.
3. **Same function, empty `origin`, empty `commit`, empty `after`.** Correct. Both passes return nil, nothing is stamped, `released` is nil, and `len(released)` is 0, so `run.applied` is unchanged.
4. **Same function, `storeErr` set and no park lifted.** Correct. Both passes return `(nil, nil)`, no error is raised and nothing is warned.
5. **Same function, `storeErr` set and the commit pass meets a lifted park.** Correct. Releases only happen when `storeErr` is nil, so the origin pass cannot have mutated `after` before the commit pass errors. The function returns `(nil, err)` and `after` is untouched. Apply warns, and `released` being nil leaves `run.applied` as it was.
6. **Same function, a slug parked on both sides and lifted.** Correct. The first pass releases it and the second skips it because it is no longer a draft. The slug appears once in `released`.
7. **`releaseUnparkedRaddleParts`, the new `!task.Released.IsZero()` guard on the direct-write path.** Correct. In `boardCriticalSection`, `fn` leaves a draft's `Released` as loaded. Queue moves stamp only queued tasks, and `stampReleases` runs after the release call. So a draft in `after` with a zero stamp in `loaded` still has a zero stamp, and direct-write behaviour is unchanged.
8. **Same guard on the replay path, origin stamped and the commit unstamped.** Correct. Origin's earlier release kept its stamp through the field merge, and the part stays a draft.
9. **Apply, a commit with only a release (otherwise empty).** Correct. `run.applied` becomes true, `assignHandles` runs, `store.Save` writes `store.tasks` (the `after` passed in), and the board is re-rendered.
10. **Apply, a commit refused whole by `refuseOverAnotherMachinesNewHold`.** Wrong; see F1.
11. **Apply, a raddle store directory set aside.** Correct. Its files are not written, so `ReadRaddleStore(req.Dir)` reads origin's store without that directory.
12. **Test rows.** Correct. Without the fix, both rows leave p1 (and p2) a draft with no stamp, so both would fail.

## Findings

**F1 — MEDIUM, design**
- **Location:** `internal/boardengine/raddlefile.go:560` (`releaseReplayedRaddleParts`, commit pass) and `internal/boardengine/replay.go:614`.
- **Summary:** The commit's entries count as a "before" side even when the commit's own park did not land, so a park nobody lifted reads as a lift and the part is released.
- **Case 1, commit refused whole.** The local commit parks a draft part X. X is filed in the store, is unreleased and unparked on origin, for example a beam-shape part whose project is already a beam but which `ReleaseRaddleParts` has not released yet. Origin gained another machine's hold, so the hold check refuses the commit whole and no board.json change is applied. `releaseReplayedRaddleParts(run.origin, commitTasks, store.tasks, …)` still runs with `commitTasks`, which holds X parked, while `after` (origin's board, unchanged) holds X unparked. The commit pass releases X, stamps it, sets `run.applied`, and saves board.json. A commit the doc says applies "none of its board.json change" now writes a release to the board, and the release follows from a park that was added, not lifted.
- **Case 2, park change lost or refused.** The same happens when the commit's park change on X, or on X's project, is reported lost or refused by the merge.
- **Evidence:**
  - `replay.go:105-134`: the hold check skips every entry change.
  - `replay.go:174-179`: the release call is passed `commitTasks` unconditionally.
  - `raddlefile.go:524-529`: a part parked in `loaded` and unparked in `after` counts as a lift.
  - `raddlefile.go:539`: `HeldForBeam` holds a part draft only while its project is no beam.
  - `loomshed/raddlefile.go:443`: beam-shape parts are filed with `ReleaseParts` false.
- **Fix direction:** judge the commit side only for entries whose park comes from the parent, the board the commit started from, rather than from the commit's own change. Alternatively, skip the commit pass when the commit was refused whole and for slugs whose park change was lost or refused.

## Tool calls

1. `grep` for `ReleaseParts` and `HeldForBeam` assignments outside tests, to find which filings leave a filed part unreleased and unparked, the precondition for F1. My context lacked the filing callers.

I created no throwaway repository.
