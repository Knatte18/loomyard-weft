```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked every claim, bound and guarantee in the record. 2 are broken and 2 more are weak.

**Findings**

1. `MEDIUM` — D6 and the D6 acceptance criterion: the cost figures may come from another run's measurement.
   - D6 takes the before and after costs from `lym gate report --slug test-cut-loom-plan`'s `package_costs`.
   - `--slug` does not filter `package_costs`. With the slug it still returns 280 entries, the whole hub's baselines, and 0 rows for this slug.
   - Each entry's `latest` is the newest cost from any run on the machine. For example, loomcli's `tier1` latest was measured on septim at 15:24 by some other run.
   - Counterexample: a peer run's `finalize` or whole-tree gate runs after this run's last `tier1` call. `latest` then holds that run's count for an unchanged or differently merged `loomcli`, so the "after" figure is not the cut's.
   - The Constraints line admits the source is unknown, but D6 offers nothing that proves the figure reaches the run's own call.
   - Fix: take the figures from the run's own gate calls, the cost line printed by the run's whole-package `tier1` call. Or require that the entry's `measured` time and `host` match that call.

2. `MEDIUM` — D2 against D5: the shuttle outcome mapping is both kept and deleted.
   - D2 makes burlerengine's mapping from a shuttle outcome and the gate answer to a review or fix result a pure function with a table.
   - D5 deletes "the shuttle's outcome mapping in `burlerengine`" as a lower package's own answer.
   - One plan writer can read both as the same rule: build the table in D2, then delete its rows under D5. Or skip the move under D5 and leave the rule untested.
   - Fix: D5 should name only what the shuttle itself classifies, such as wait outcomes, and say that burler's choice over that class stays as the D2 row.

3. `LOW` — D4: lowering `builderCallCap` to the exact count creates merge breaks.
   - Holds: `scankit` passes when `total &lt;= limit`, so setting the cap to the remaining count makes one more call site fail.
   - Counterexample: another run adds a `loomcli` hub step and lands on the parent while this run is in flight. The merge then fails the cap test, at this run's Finalize or at the other run's.
   - The record's Open risks does not name this interleaving.

4. `LOW` — Open risks: the export-for-test line describes a case that cannot happen.
   - It says "a deleted export-for-test that another package's test uses stays".
   - An `export_test.go` symbol is visible only to its own package's external tests, so no other package's test can use one.
   - The real risk is an exported production function that only other packages' tests or kits call, such as through `plankit`. D5's rule of deleting what "nothing reads" could remove it, and Constraints' `PATTERN-test-only-code` line points the other way.
   - Fix: reword the line to cover that case.

**Claims that held**

- D1: only `loomcli` and `planglyph` run git at `tier1`, and `burlerengine`'s `tier1` process is its re-exec. The `package_costs` rows confirm it.
- D4: the 4 `tier2` loomcli flows (Require counts), the 8 `planglyph` `tier1` tests, and the `burlerengine` cross-process `tier1` test and `tier3` tests all exist.
- D4: the builder cap compares with `&lt;=`, so "the cap test fails on one more" holds.
- D5: `TestValidate_GoldenFixture_ZeroFindings` is named by `pattern/PATTERN-sole-parsers.md`, and it is the only test in the six packages that a pattern background names.
- D8: the only `pattern/` mention of a test file in the six packages is `PATTERN-loom-core`'s `builderbudget_test.go`, which D5 keeps.
- Open risk on `git-reads-in-process`: its records name no `loomcli` or `planglyph` path, and its changed paths are in `gitrepo` and `fabricengine` only. "Edits none of the six" holds today.
- D2 bound "words kept" and the `PATTERN-leaf-packages` constraint: no counterexample found, since a moved rule over facts needs only the standard library.
- D4 planparser `tier0` file I/O: temp-dir I/O is allowed at `tier0` and starts no process. Holds.
- D7 tier lint and tier purity: these are standing guards. Holds.

**Tool calls**

1. Grepped `scankit`'s `RequireFixtureBuilderCap` comparison and `loomcli`'s cap constant, because my context lacked whether equality passes.
2. Grepped `pattern/*.md` for test-file paths of the six packages, because my context only had a check of backticked test function names.
3. Ran `lym gate report --slug` and counted `package_costs`, and grepped the `git-reads-in-process` records for `loomcli`/`planglyph`. My context lacked whether the slug filters costs and whether that peer plans `loomcli` changes.
