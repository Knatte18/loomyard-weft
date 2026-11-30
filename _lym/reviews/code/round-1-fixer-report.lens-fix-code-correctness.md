```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check that the code changed by the fixes is correct.

no findings

I traced these against the code already in context:
- **Narrowing:** `RunsWhole`, `keyRunsWhole` (nil lookup, load error, missing key, `diff` scope) and the `gateAndFix` condition behave as documented. The fixer's re-run still takes `fz.gate`, which has no `overDiff`.
- **Pass filter:** no whole or tree-scoped gate call holds ` -- ` or opens with the red-first prefix, `--stop-on-fail` included. Finalize's own failed-tests rerun now no longer counts as another call's pass.
- **Wiring:** both `verifySource` constructors fill `gateRunsWhole`, and member landing deps use `planVerifySource`. The red-first exclusion has no test row.
- **`words()`:** `--diff` now reaches the detached runner and changes the key directory.
- **Tests:** the fixer's break-and-restore runs showed the new and moved rows failing, apart from the red-first clause, which no row covers.
- **`every_run.awk`:** its 4-slot and 2-slot rows match the report table. The 3-slot row differs only because records have accumulated since the 16:30 snapshot.

Tool calls made: none.
