```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set, which is the `## Design decisions` edit in `_lym/landing/summary.md`.

no findings

The new text agrees with the `## Change` section: `yes` and `off` are text the `!!bool` tag cannot decode, and `1.5` on an integer key still keeps the tag and is refused. It also agrees with `scalarSetTag`'s doc and code and with `checkTaskSetting`'s accepted values for `beam.autonomy`.

Tool calls: none.
