```yaml
lens: fix-affected-set
outcome: reported
```

fix-affected-set lens: I reran the search behind each finding whose premise is a set, to check the fix covers every member.

Findings left unchecked: none. F2 rests on one wiring site, not a set, so it had no search to rerun.

- **F1 (the parent resolver):** no `ParentOfRecorded` is left anywhere, so `hubgeom.ParentOf` is again the one exported parent resolver. The other direct `fabricengine.ReadOriginFor` callers were there before this diff and none of them stands in as the owner readers' parent resolver. `DobbyParents.Of` now calls `ReadOriginFor` only to learn whether the record exists, and takes the answer from `ParentOf`.
- **F3 (readers of pass exit 82):** the code reaches only two readers, `passes.go:599`, which already counted it as no failure, and `starts.go:732`, which the fix changed. The fix covers both.
- **F4 (where docs name the run-watch hold):** only `docs/overview.md:955` names it, and that line now names the live-driver hold.

no findings

Throwaway repositories created: none.

Tool calls:
1. Searched the Go sources for `ParentOfRecorded` and `ReadOriginFor(` callers, to rerun F1's set; my context held only the files the fixer read.
2. Searched for readers of `PassExitCovered`, `PassExitDriverLive` and literal 82, to rerun F3's set; my context lacked `passes.go` and `drive.go`.
3. Searched `docs` and `pattern` for text naming the run-watch hold, to rerun F4's set; my context held only `overview.md:953-957`.
