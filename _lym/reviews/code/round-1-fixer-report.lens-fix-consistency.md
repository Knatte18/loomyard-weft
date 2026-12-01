```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens on the round-1 change set.

Findings:

1. **LOW** — `internal/dobbyengine/loop.go:65`, the `Deps.Watch` doc.
   - F11 added the hibernate request to the `WatchChanges.All` doc (`loop.go:51`) and to `doc.go`.
   - The `Watch` doc, a few lines below, still lists the watched set as "the prime's batten runs and status directories, `board.json`, and the pause records". It omits the hibernate request.
   - Evidence: `dobbyWatchDirs` in `internal/beamcli/dobbywatch.go:47-48` adds the hibernate request's directory when `hibernateRequestPath` is non-empty, and `internal/beamcli/dobbydeps.go:418` passes it.
   - Twin of the F11 fix, left as it was.

No other inconsistencies found.
- No stale `reservedPrefix` or `lymVariablePrefix` reference remains.
- No other hand-rolled `"LYM_"` prefix constant exists in non-test code.
- The `NewRunListing` signature has one caller, `dobbyreads.go`, and it is updated.
- The `listRuns` and `doc.go` text agrees with the `dropsHeldRun` behaviour.

Tool calls:
1. grep (go and md) for `pause records or the runs`, `reservedPrefix` and `"LYM_"`: to find stale twins of the renamed constant and the All doc.
2. grep for `hibernate` in dobbyengine and `dobbydeps.go`: to check where the watch set is described.
3. grep for `board.json` in `dobbydeps.go`, `dobbywatch.go` and `loop.go`: to find other docs listing the watched set, which turned up `loop.go:65`.
4. grep for `HasPrefix` with `LYM_` in non-test code: to look for another prefix constant.
