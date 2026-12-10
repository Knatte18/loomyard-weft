```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 Choice A proposal that the fixer carried out, which counts only landings whose run's parent is the dobby's own beam.

No findings.

Cases I built against the proposal:
- **Nested self-driven beam C under B:** C's runs have parent C, and `DriverOf` stops at C because it is not root-driven. B never lists them and C's own filter keeps them. Not wrong.
- **Root-driven R under self-driven B:** `Of(r1)` answers "r", which is not B's slug. The landing still counts toward B's tidy and B's description leaves it out. This matches what the summary now says.
- **Beam pair absent on this machine:** `hubgeom.ParentOf` still reads the parent from the origin record (`internal/hubgeom/parentof.go:72-73`), so a member landing into B is still described.
- **Parent unreadable:** the run is marked counted, so its landing is never described and the Warn fires once. The cost is one missed rewrite. The next own landing rewrites the description whole, so nothing is lost for good.
- **`describes()` now requires `RunParent`:** production wires it beside the other describer seams on every beam dobby (`dobbydeps.go`), so an in-flight describer is never orphaned.
- **Summary bullet:** it keeps the describer gap and drops the closed Beam-Await sentence, as the proposal asked under Choice A. It contradicts nothing else in the file.

Tool calls:
- `grep` of `hubgeom.ParentOf` and its doc comment: my context lacked the parent's answer space, needed to confirm `Of` returns a slug comparable with `geom.Slug`.

I created no throwaway repositories.
