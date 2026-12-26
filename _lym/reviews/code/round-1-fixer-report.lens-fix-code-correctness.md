```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the change set (commits 25dc08605 and 73e5446a0).

no findings

The F1 changes only touch comments. F2 and F3 only remove a test row and its fake field, and rename test identifiers, so no production behaviour or caller signature changed and no test was added. The other rows use nothing that was removed: `perGap` is still read by the gap row, and the single remaining `keyTimesReed` construction matches the new fields. The second gate run passed with 0 failures.

Tool calls: none.
