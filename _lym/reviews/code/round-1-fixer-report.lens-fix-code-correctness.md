```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code changed by this round's fix.

no findings

I traced these paths against the changed code and found no wrong result, no broken caller and no added assertion that would pass with its defect in place:

- **`covered` and `subtract`:** whole, package-only, partial, over-budget, listing-error and inert-carry paths.
- **`recordPass` and `with`:** the run lists for whole, package, merged and carried-plus-run entries, including a pass that wrote no log.
- **`runGreenAware` and `report`:** `reused_from` on carried, partial, rerun, blocked and empty-scope records.
- **`runReport`:** the order of the abandoned, build, carried, partly carried and tier-run counts.
- **Added tests:** the subtract rows, the run-merge steps, the `report_test` row and both `scopes_integration_test` cases each assert a value the defect would change. The F6 `(not written)` change has no test; the review did not raise it as a coverage gap.

Tool calls: none.
