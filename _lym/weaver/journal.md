## Batch 01-lymtemp-area-root, attempt 1

Card 10's `TestEnd` row passes four listed records, not three: two admitted, one refused and one the caller,
since the card's "refuses one, signals two, spares the caller" needs a fourth.
`Root.NewRun` keeps each run in a package-level slice, so the run's lock file stays open for the process's life.
A gate's cold fixer edited `internal/lymtemp/root_test.go`, `area_root.go` and `doc.go` during card 1.

Reads:
- `internal/lymtemp/root.go`: Root type, openRoot, resolveRootPath (the area-root branch lives here).
- `internal/runproc/end.go` lines 54-262: End verbs, ender seams and the `end` loop that `endListed` follows.
- `internal/runproc/end_test.go` lines 133-175, 407-471: TestEnd table struct and its run loop, over the scripted `world`.
