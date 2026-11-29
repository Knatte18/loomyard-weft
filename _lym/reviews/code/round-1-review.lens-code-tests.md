```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, find the test row that would fail if the behaviour broke.

**Per behaviour, the test that pins it**

Run log (`internal/gateslot/runlog.go`):
1. A record (`.json`) goes after 14 days, so a 13-day one stays: pinned by `TestWriteRunRecord/PrunesRecordsPastTwoWeeksAndLogsPastThreeDays` and by `TestSweepRunLog` (`aged.json`, `young.json`).
2. A log (`.log`) goes after 3 days, using the production constants: pinned by `TestWriteRunRecord/PrunesRecordsPastTwoWeeksAndLogsPastThreeDays` (`old.log` at 4 days, `recent.log` at 2 days).
3. The size cap keeps the newest logs: pinned by `TestSweepRunLog` (`oldest.log` removed).
   - A total that lands exactly on the cap: none. `>` versus `>=` is unpinned.
   - Ties broken by path when mtimes are equal: none.
4. Files that are neither `.json` nor `.log` are untouched: pinned by `TestSweepRunLog` (`notes.txt`). A directory whose name ends in `.log` or `.json`: none.
5. A dry run lists what an apply removes and removes nothing: pinned by `TestSweepRunLog` (its apply false/true loop).
6. An absent directory returns nothing and no error: pinned by `TestSweepRunLog` (its last assertion).
7. The returned list is sorted: none. Without `slices.Sort` the test's input gives the same order (see finding F4).
8. A failed list (any error but not-exist) is returned: none.
9. A failed removal is returned after every other path is tried: none. `pruneRunLog` logging that failure: none.

Build cache (`internal/buildcache/buildcache.go`):
10. `Trim` with a scoper that has no row reports Skipped: pinned by `TestTrim/ScoperWithoutARowIsSkipped`, and by the cleanup integration test's `none` scoper.
11. `Trim` on the go row finds the cache through the real `go env GOCACHE`, removes old entries and gets the report exactly: pinned by `TestTrim/GoScoperTrimsTheCacheTheGoCommandNames`.
12. `Trim` with no `go` on PATH reports Skipped and no error: none.
13. `Trim` when `go env` fails, or returns `off` or an empty value, returns an error: none.
14. `trimGoCache` counts and removes only old `<2hex>/<64hex>-a|-d` regular files, skipping other names and directories: pinned by `TestTrimGoCache` (dry run and apply rows).
    - An entry exactly at the cutoff: none.
    - A directory-shaped `<64hex>-d` entry, the go command's executable cache entry, under a hex subdirectory: none. Skipping it is an unpinned choice.
15. `trimGoCache` refuses a directory without a README: pinned by `TestTrimGoCache/RefusesADirectoryWithoutTheReadme`.
16. `trimGoCache` neither counts nor errors on an entry another process already removed: none.
17. `trimGoCache` returns removal or subdirectory-read failures after trying every other entry: none.

`lym cleanup` (`internal/cleanupcli`):
18. The `logs` segment adds the gate run log sweep, listing the old log on a dry run and removing it on apply while the young log stays: pinned by `TestCleanupVerb_RefusesOutsideThePrimeThenListsAndThenRemovesEverySeededLeftover`.
19. A `logs` segment error from the gate sweep is returned beside the list: none. A failed trace sweep skipping the gate sweep: none.
20. The segment order, with `buildcache` between `logs` and `temp`: pinned by `TestPrimeSegments` and the integration test.
21. The `buildcache` segment reads the scoper from the hub's gate config and reports the skip: pinned by the integration test, but its `skipped` clause is vacuous (finding F3). `scoper == "none"` does pin the config wiring.
22. The `buildcache` segment's `LoadConfig` failure path: none.
23. The command's context reaching the `go env` child: none.

**Findings**

- **F1 — MEDIUM, design. `internal/buildcache/buildcache.go:110`.** The skip when `go` is missing from PATH has no test. A broken `errors.Is(err, exec.ErrNotFound)` branch would turn every non-Go host's cleanup into a failed segment. `TestTrim` could pin it with `t.Setenv("PATH", t.TempDir())`. Evidence: `buildcache.go:109-113`; `buildcache_integration_test.go` has only the go and none subtests.
- **F2 — MEDIUM, design. `internal/gateslot/runlog.go:718-724`.** `SweepRunLog`'s new error returns have no test: the failed removal, returned after every other path is tried, and the failed directory list. The cleanup `logs` segment reports this error (`segments.go:144-146`). `permkit.Chmod` on a read-only run directory could pin it. Evidence: `runlog_test.go` `TestSweepRunLog` seeds only removable files.
- **F3 — LOW, design. `internal/cleanupcli/cleanup_integration_test.go:210`.** The clause `cache["skipped"] == ""` can never fire. `Report.Skipped` is tagged `omitempty` (`buildcache.go:84`), so a report that was not skipped decodes with the key absent, `nil != ""`, and passes. Assert `cache["skipped"]` is a non-empty string instead.
- **F4 — LOW, design. `internal/gateslot/runlog_test.go:814`.** The documented sorted order (`runlog.go:245`) is unpinned. `wantRemoved` equals the order the scan appends in, which is name order (`aged.json`, `aged.log`) then cap-doomed (`oldest.log`). Removing `slices.Sort(doomed)` still passes. Add a row where a cap-doomed log sorts before an age-doomed file, such as `a-oldest.log`.
- **F5 — LOW, design. `internal/buildcache/buildcache.go:163-171`.** Two behaviours in `trimGoCache` have no row: an entry gone before its removal is neither counted nor an error (the doc at `buildcache.go:138`), and failures are aggregated (`:178-180`).
- **F6 — LOW, design. `internal/gateslot/runlog_test.go:808`.** No row pins the size cap's equality edge. `TestSweepRunLog` uses a 25-byte cap and 10-byte logs, so 20 and 30 never hit 25 exactly, and a change from `>` to `>=` passes. Make it a 20-byte cap, or add a row.
- **F7 — NIT, design. `internal/buildcache/gotrim_test.go:279-285`.** No seeded row is a directory-shaped `<64hex>-d` entry, so the choice to skip the go command's executable cache directories is unpinned either way.

Tool calls: none. Everything came from the inherited context.
