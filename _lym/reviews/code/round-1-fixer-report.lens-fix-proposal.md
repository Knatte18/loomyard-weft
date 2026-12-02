```yaml
lens: fix-proposal
outcome: reported
```

Findings (fix-proposal lens):

**1. MEDIUM — F2's `adoptLegacyVisitDir` moves the directory but leaves the record's absolute paths pointing at the old one.**
- Changed text: `internal/loomcli/gatefixer.go`, `adoptLegacyVisitDir` and the `os.Rename(legacy, visit)` call.
- Summary: the fixer an older build left running can never be seen to finish after the move, so the upgrade still ends with a fixer that is never read.
- Evidence:
  - `record.go:56-57` stores `ReportPath` and `ReplyPath` as absolute paths. `spawn.go:147-148` writes them from `spec.ReportPath` and `spec.ReplyPath`.
  - An older build's record therefore holds `.lym/shed/<run>/gatefix/<visit>/<entry>/reply-N.md`.
  - `await.go:65` and `await.go:122` look for the reply at `rec.ReplyPath`, not at the store's `replyPath`. `rowgate.go:310` reuses `rec.ReportPath` and `rec.ReplyPath` when it replaces an interrupted fixer.
  - After the rename, the legacy directory is gone. The still-running old fixer writes its reply to the old path, which no longer exists or sits in a recreated directory the store never reads. Await therefore finds no reply, and the fixer ends at the timeout. A replacement fixer is launched on the old paths too.
  - The review's own premise was "a fixer left live is never read again". The proposal fixes that for the records file only. The fix and its test seed `records.json` and never check the paths inside the records.
  - A sound change is to rewrite each moved record's `ReportPath` and `ReplyPath` into the new directory, or to leave the legacy directory in place and read it. The review marked only "same filesystem" as unverified.

**2. LOW — F2's adoption can lose a record when the new directory exists but is empty.**
- Changed text: the `os.Stat(visit)` early return in `adoptLegacyVisitDir`.
- Case: the new binary creates `visit` for any reason before the legacy fixer's visit is looked up. The legacy records are then never adopted and the old fixer is orphaned again.
- Evidence: `spawnAndJudgeAgain` calls `os.MkdirAll(store.dir)`, but only after `liveRecord` has already resolved `VisitDir`. Another entry of the same visit, such as a `waitOnly` one, calls `rowVisitDir` first, so the order is safe in the usual case. I did not check every path, so I put this at LOW.

**3. LOW — F8 is a partial fix for the overstated time.**
- Changed text: `markEnded` and its call in `rowgate.go`'s interrupted, non-replace branch.
- Case: `outcome.endedAt` is zero when the wait ended through an error path. `markEnded` then stores nothing, and a later poll still stamps its own time. This matches the review's "unverified" note and is acceptable. I found no worse case.

I found nothing wrong in F1, F3, F4, F6, F7, F9 or F10.

Calls: 1 Bash grep of `ReplyPath` and `ReportPath` in `internal/gatefixer/*.go`, because my context did not show how Await and the replacement spawn read the reply path. I created no throwaway repositories.
