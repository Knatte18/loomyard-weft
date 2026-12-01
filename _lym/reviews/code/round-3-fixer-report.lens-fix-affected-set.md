```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Task: check that the fix covers every member of the sets the findings rest on.

**F16, the stand-in types.**
- The types the range adds are `limitWaitEngine`, `limitReadingEngine`, `stopReed`, `UsageLimitEngine` and `UsageLimitSignalEngine`.
- The inventory now names all five: `UsageLimitEngine` and `UsageLimitSignalEngine` in the `shuttlefake` row (`no-fake-other-modules.md:53`), `stopReed` in the `*Reed` row (`shuttle-reed.md:73`), and `limitWaitEngine` and `limitReadingEngine` in the `fakeEngine` row (`shuttle-reed.md:74`).
- The commit trailer names the same five.
- The range adds no other type or constructor ending in `Engine` or `Reed`.

**F17, the writers that reload `run.state` from the record.**
- The callers of `updateRelaunchRecord` are the begin and finish waits, which fold the unrecorded waits, and the relaunch-mark writes in `stop.go` and `accountrelaunch.go`, which do not.
- Those writes do not fold, but they also do not clear `unrecordedUsageWaits`, so the `observePause` loop still counts the wait. They are not a gap.
- `Stop` reloads `run.state` at `stop.go:53` and `:59`, but a stopped record is terminal, so it does not matter for the deadline.
- `relaunch.go:84` only restores the previous copy.

Tool calls:
1. One grep over the `shuttleengine` sources, the range diff, and the docs. My context lacked the full set of `run.state` writers and the stand-in types the range adds.
