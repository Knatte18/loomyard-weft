```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fixes for F1, F2 and F3 cover every member of the sets their premises rest on.

No findings.

- **F1 (every end of a judge session):** `agent.Call` in `internal/driftengine/verify.go` is reached only through `runAgent`, so one non-Done branch covers it. The other call at `internal/driftengine/expect.go:247` runs the expect agent. The guard window and `changeTime` apply only to the judge mark, so it needs nothing.
  - The non-Done outcome with `err != nil` still returns without recording an end, as the review's `fix` specified.
- **F3 (every writer that clears `SnapshotLost`):** the only two are `closeJudgeSession` (`verify.go:439`), which zeroes the whole mark and so clears `EndedAt` and `CheckedAt` too, and `resumeJudgeSession` (`verify.go:609`), which now resets them. The setter at `verify.go:680` is `recordSnapshotLost`, which leaves the mark as it is, as the review's `fix` expects.
- **F2 (every clock read around the scan):** `changedSince` is the only function that reads the clock beside `snapshot.Changes`. Its callers `settleOpenSession` and `judgeSessionChanged` pass the mark through unchanged.
- **New `ended_at` key:** a search of the repository outside `.git`, `_lym` and `.lym` finds `guard_halt` and `checked_at` only in `internal/driftengine/records.go`. No doc or schema lists the mark's keys, so none needs the new key.

I created no throwaway repositories.

Tool calls:
1. Ran a grep over `internal` (non-test Go files) for `SnapshotLost = `, `.CheckedAt`, `EndedAt`, `agent.Call` and `NewMultiLLMProducerSourced`. My context lacked the full list of call sites and writers.
2. Searched the repository for `checked_at` and `guard_halt` outside Go. My context lacked any view of docs or schemas.
