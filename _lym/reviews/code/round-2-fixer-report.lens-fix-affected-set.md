```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the F1 fix covers every member of its set, meaning the boolean keys and readers affected by YAML 1.1 spellings landing.

Findings I left unchecked: none (the review has only F1).

**BLOCKING**: `_lym/landing/summary.md`, `## Design decisions`, the new sentence "A YAML 1.1 boolean spelling … on a boolean key is now written as text and lands, since a Go bool decodes it as true or false; `beam.autonomy` refuses it …".

The sentence, and F1's accept choice behind it, miss the boolean keys that are also read untyped. `beam.autonomy` is not the only reader that does not give `yes` its boolean meaning.

- **How the untyped read works:** `internal/configreg/settinglookup.go:75-84` decodes the resolved config into `map[string]any`, where plain `yes` or `on` is a string.
- **Silently read as false:** `internal/loomcli/parentseatwiring.go:117-121` (`askParentSetting`) logs a warning and returns false for a non-bool. The `review_ask_parent` and `judge_ask_parent` keys are typed `bool` (`internal/loomengine/config.go:477,502`, `internal/driftengine/config.go:144`), and their template values are `false`.
  - By reading the code (not run), a `--set …review_ask_parent=yes` therefore passes a typed loader's write check and then behaves as false.
  - Before this change the write was refused.
- **Refused later, at use:**
  - `internal/loomcli/raddlewiring.go:142-145` (`raddle_auto_approve`)
  - `internal/shedbuild/entrygate.go:192-194` (boolean `entry_gate` checks)
  - `internal/battencli/arm.go:906-908` (`batten.open_window`)
- **What this means for the fix:** the text states a behaviour the code does not hold for these readers. Accepting the spellings ships a setting that does the opposite of what was typed. Either the description must say so, or `scalarSetTag` must keep `!!bool` for these spellings so the write is refused as before.
- **Not verified:** I did not check that each of these modules' write checks decodes into the typed struct.

Tool calls (3 of 6):
1. grep for `*bool`, `.(bool)`, `UnmarshalYAML` and refusal wording: my context held only plain `bool` struct fields.
2. grep around the `.(bool)` config readers: those function bodies were not in context.
3. grep for the setting reader and boolean template keys: how `Setting` decodes was not in context.
