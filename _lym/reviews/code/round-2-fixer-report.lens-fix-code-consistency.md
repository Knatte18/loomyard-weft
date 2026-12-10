```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F1 change set against the callers, tests, docs and cross-references around it.

no findings

My list (findings whose set I left unchecked): none. F1 is the only finding I own. Its set is the places that describe or use the created-stamp bound, and my one search covered them. The changed doc comments in `internal/reportengine/raddle.go` (`storedSketch`, `ComputeRaddle`, `listStoredSketches`, `raddleRow`, `runsOfStore`) now say "filing commit". No other doc in `internal/reportengine`, `internal/reportcli` or `docs` still describes the old bound. `doc.go`'s Raddle section never stated it. `RaddleStoreEntry.Created`'s doc in boardengine still describes the Sketch's stamp, which is correct, because the stamp's other users (the start guard, the slug rule, raddlewiring) keep reading it. In the test file, `storeSketch` and the reused-slug row agree with the new `storeSketchCreated` signature. The other rows land runs at hour 40 or later, after the store commit at hour 20, so each run still falls inside its store's bound.

Throwaway repositories created: none.

Tool calls:
- One grep of `internal/reportcli`, `internal/reportengine` and `docs` for text describing the store's run bound. My context only showed the files the fixer read, not the CLI help or the docs.
