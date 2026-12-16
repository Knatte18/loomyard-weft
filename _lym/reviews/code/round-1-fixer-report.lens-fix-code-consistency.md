```yaml
lens: fix-code-consistency
outcome: reported
```

No findings.

Task: check the F1/F2 change set (`rerootedLine`, `withRerootedTargets`, `markedScope`) for agreement with its surroundings and the sets it had to cover.

Sets I left unchecked: none. The only set in the findings is the callers of `targetsIn` and the reroot line, and I covered it with one grep.
- **`targetsIn` callers:** these are `withRerootedTargets` (`targetpath.go`), `markedScope` (`only.go:95`), `changereach.go:148` and `targetpath_test.go:50`. `changereach.go:148` only computes packages outside the targets and prints nothing, so it needs no line. The `--guards` importer vet's reroot is not a caller in this grep, so I left it unchecked. The review's holistic note says that vet reroots its own copy.
- **Reroot line text:** the one assertion on it is `test_integration_test.go:1764`. It has one target, and that target changed, so the new per-changed-target output matches it.
- **Docs:** `doc.go:185-187`, the `-C` help (`cli.go:145`) and `stepsdoc.go:129` still agree with the code. `doc.go` says "a stderr line says so", which now holds on the marked path too, since `markedScope` prints the line. The new line says "the marked scope runs in <dir>", and that wording would be inaccurate only if the dir were empty. `dir` comes from `guardScanDir` and takes the same value that `inv.dir` takes on the listed path, so the fix adds no new inconsistency.

Tool calls:
1. grep for `targetsIn`, `names nothing`, `rerootedLine` and `withRerootedTargets` under `internal` and `cmd`. This showed the callers, the asserting test and the doc references, which my context lacked.
2. Read of `doc.go` lines 180-194. This confirmed the doc wording against the new behaviour, since the file was not in my context.

I created no throwaway repositories.
