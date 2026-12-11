```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency lens over the fix's change set.

Findings whose set I left unchecked: none.

1. **LOW**: `internal/tenting/tenting.go`, the `Check` doc (the exported twin of the `probeScript` doc).
   - **Summary:** F1's new failure mode was added to the `probeScript` doc only.
   - **Evidence:** `probeScript` now says "Given a path to judge, a walk that cannot run, as with no find to start, ends the script with a failing status." `Check` still lists only "A start tenter refuses, or whose shell cannot run, is an error that matches ErrRefused". A shell that runs but has no `find` is neither, yet `Check` with guarded paths now returns `ErrRefused` for it. F5 updated both docs, so the two are kept as twins.

2. **LOW**: `_lym/landing/summary.md`, "Design decisions", the test bullet.
   - **Summary:** It still describes the test as it was before F2 and F6.
   - **Evidence:** It reads "So it uses a directory whose path is too long under `PATH_MAX` for the probe's file name, holding a short-named file. Only that file, found by the walk, makes the directory count." `probe_test.go` now builds two such directories, one whose file is 0o444 and takes the `opens` route, and builds them on Linux only.

The other sets agree with the fix:
- **F5:** both "restored at once" sites are changed.
- **F3:** both research docs carry the same new clause, and my narrow search found no old figure left in `docs` or `internal`.
- **F1 callers:** `codeRunConfinement` and `revivalLine` pass no guarded paths, so the new guard does not reach them.
- **`internal/shuttleengine/doc.go`:** its probe description still holds.

No throwaway repository created.

Tool calls:
1. Broad `git grep` for the timing figures (output too large, not read further): my context lacked a repo-wide search for them.
2. `git grep` for mode-restore claims: my context's search covered `docs/` and two packages only.
3. `git grep` for other probe descriptions: my context had not shown `internal/shuttleengine/doc.go` or the overview's mentions.
4. Narrow `git grep` for the walk's figures: call 1 was too noisy.
5. Read `internal/shuttleengine/doc.go` lines 56-87: my context had not shown the package doc's probe text.
