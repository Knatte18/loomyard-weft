```yaml
lens: fix-affected-set
outcome: reported
```

Task: the fix-affected-set check of this round's fix.

Unchecked findings: none. F1, F3, F5 and F6/F7 had set-like premises and their searches were rerun. F2 is `decision`-class and not the fixer's. F4 has one site.

**LOW**: `internal/farmserve/doc.go:159` is the unchanged twin of F7's header.
- Changed text: `internal/farmserve/language.go:5`, which now reads "A dependency kind owns its dependency cache, its settings and preparation of a run, and the walk of its items."
- Still stale: `doc.go:159` reads "The dependency kind owns the dependency cache, the settings that point a run at it and the walk of its items." It leaves out the run preparation, which was F7's premise.

The other searches turned up nothing:
- **F1:** no reference to the removed `testdata/npmlock/README.md` remains.
- **F3:** both `fetchFile` callers hold with the wrapped error. The `has the SHA-256` and `has the SHA-512` substring assertions still match.
- **F5:** `hubNodeArch` is the only mapping to Node's architecture names. The `GOARCH` switch at `uvlock.go:255` is Python's.
- **F6:** no other text says that settings alone point a run at a kind's directory.

Throwaway repositories created: none.

Tool calls:
1. Grep for `testdata/npmlock` and `sources.txt` references: my context lacked a repo-wide search since the README was removed.
2. Grep for `fetchFile`, `writeWhole` and digest-message assertions: my context lacked the `uvlock.go` callers and tests.
3. Grep for `GOARCH` and `process.arch` in the farm packages: my context lacked any other architecture mapping.
4. Grep for dependency-kind ownership wording: my context lacked `farmserve/doc.go`.
