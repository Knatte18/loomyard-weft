```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed.

no findings

The fix changed no code or test. Its only edit is the `## Design decisions` paragraph of `_lym/landing/summary.md`. I checked that paragraph's behaviour claims against the code already in context:

- **Integer key set to `abc`:** `scalarSetTag("!!int", "abc")` cannot decode under the tag, and the text resolves to `!!str`, so it is written as text. The typed int field then refuses it at load.
- **`yes` or `off` on a boolean key:** `scalarSetTag` returns `!!str`. The encoder writes it plain, because `resolve` gives `!!str` and no forced quoting applies. The `reflect.Bool` case in `decode.go` maps the string to true or false.
- **`beam.autonomy`:** `LoadConfig` decodes into `map[string]any`, so `yes` stays a string. `checkTaskSetting` accepts only a bool or the `unattended` text, so it refuses `yes`.

I made no tool calls.
