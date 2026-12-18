```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the board entry, and flag scope with no source or goal points left unbuilt.

**Decisions** (the decision record alone; `## Goal` has two points, and the record has no `Added after Discussion` entries):
- **G1**: scale the local estimate by the host's present load, or by how the last local runs overran their estimate.
- **G2**: trim continuously. Once the caches pass a lower mark (about 80 % of the bound), start a trim of what no granted run uses while runs keep starting, so the hold at the bound comes only when the trim cannot keep up.

**Changes → decision**
- **C1**, `internal/gateslot/chooser.go`: `overrunRuns` and `overrunMaxAge`, `localOverrun`, `scaleRunTime`, the scaling in `ChooseMachine` and in `localWait`, and `Choice.LocalOverrun` with `ChoiceRecord.LocalOverrun` and `Record`. → G1.
- **C2**, `chooser.go`: `countsTowardRunTime` pulled out of `newRunHistory`, and `median` split from `medianWall`. → forced by C1, since `localOverrun` uses both.
- **C3**, `internal/gatecli/farmroute.go:340`: logs `local_overrun` in the placement trace. → forced by C1. Without it, the trace that showed the fault (its `local_finish_s` field) would not show the scaling.
- **C4**, `internal/gateslot/doc.go`: describes the overrun scaling. → forced by C1.
- **C5**, `chooser_test.go`: the two new rows, plus the `Record` assertion on `LocalOverrun`. → forced by C1.
- **C6**, `lymnet/farmserve/scheduler.go`: `rootPressure`, `trimLive` on the gauge, `background`, `liveTrimming` and `liveTrimSpent`, `runLiveTrim`, `grantPass`, starting a live trim when the caches are past the mark, and the full trim waiting for a live trim to end. → G2.
- **C7**, `trim.go`: `lowMarkPercent`, `buildCacheMarkInterval`, `itemBuildFile`, `liveTrimmable`, `pastMark` in `pressure`, `trimLive` and `removeLeastRecentlyUsed`, the `usedSince` recheck, and the `live` log field. → G2.
- **C8**, `golang.go`: marks build cache items as `itemBuildFile`. → G2, which needs to tell which items a running build survives losing.
- **C9**, `ramroot.go`: `noRoot` gets the new `pressure` signature and a `trimLive` stub. → forced by C6's interface change.
- **C10**, the hold text in `weigh` (`scheduler.go:473-474`). → forced by C6, since a live trim can now lift the hold.
- **C11**, `lymnet/farmserve/doc.go`: describes the live trim. → forced by C6 and C7.
- **C12**, the tests: `scheduler_test.go` (`fakeRoot`, `inlineLiveTrims`, the renamed test and the two new subtests), `trim_test.go` (the new argument and the build-file row) and `trim_unix_test.go` (the new live-trim test). → forced by C6, C7 and C8.

**Decision → changes**
- **G1**: C1, with C2–C5 forced. Built, using the overrun option the entry names.
- **G2**: C6–C8, with C9–C12 forced. Built, partly: see Finding 1.

No change traces to no decision. No commit carries a `Pattern-Departure:` trailer, and none is needed.

**Findings**

1. **LOW, scope.** Location: `lymnet/farmserve/trim.go:106-114` (`liveTrimmable`), with `lymnet/farmserve/golang.go:41-47`.
   - **Summary:** G2 asks for a live trim of "what no granted run uses". The diff live-trims only the log, Go build cache files and prebuilt binaries. Dependencies, tree stores, kept builds and every other language's cache stay out, even when no granted run uses them.
   - **Effect:** a farm whose caches are mostly NuGet, cargo, npm or uv entries, or tree stores, still reaches the hold at the bound with nothing a live trim can take. That leaves the entry's "hold only when the trim cannot keep up" only partly built for those farms.
   - **Evidence:** `liveTrimmable` returns false for every kind but `itemLog`, `itemBuildFile` and `itemPrebuilt` (`trim.go:107-113`). Only `goEnvToolchain.cacheItems` sets `itemBuildFile` (`golang.go:38-47`).
   - **Note:** the comment at `trim.go:105` gives the reason: a granted run may have been told the farm holds such an item. The narrowing is a judgment the entry leaves open, so it is LOW: either the farm states the limit to the operator or extends the live trim later.

Tool calls: none; my context held everything this lens needed.
