# Drop hubevents.WebLogFilePath, which only tests called

`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` named `internal/hubevents.WebLogFilePath` as reached by no main package:
the web log's writer and replayer join the Bolt checkout with `WebLogFileRel` themselves,
so only the tests of `hubevents` and `shuttlecli` called the helper.

The change removes the function from `internal/hubevents/event.go`.
The three test sites that read or seed the web log now join their directory with `hubevents.WebLogFileRel` inline.

## Design decisions

- Removed rather than moved into a `_test.go` file: the callers sit in two packages,
  and an `export_test.go` in `hubevents` would not reach `shuttlecli`'s tests.
  A shared kit for one `filepath.Join` is more than the three call sites need.
- No production caller was invented for it: the writer and replayer work from the record file's relative path,
  which they also use to name the file in commits and replays.
- The bug's test is the existing reachability guard, which fails on the merge base and passes with this change;
  the diff changes only tests that pass on both.

## Merge danger

**Door:** two-way
**Blast radius:** hubevents
