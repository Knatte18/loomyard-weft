```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out (F1, F2, F4, F5). F1 and F4 hold, F2 has one finding and F5 has one.

**1. MEDIUM: F2, the "failed push does not stop the verb" claim is broader than the code**
- **Changed text:**
  - `internal/configcli/doc.go`, Presets: "A failed push does not stop the verb, since the module's commit has landed".
  - `applyPreset`'s doc comment: "A module committed whose push failed counts as written".
- **Case:** `Bolt.PushRecorded` returns whatever `pushClassified` returns, and not every push error is a `*PushFailedError`. Its doc says "A takeover or a *fabriccore.Refusal it reports is returned as is, with no record and no notice" (`internal/fabricengine/pushclassified.go:116`). `PushVerdictReturn` also returns a raw error (`pushclassified.go:149-153`).
- **Result:** on such an error after `CommitWritten` succeeded, the preset still stops. It reports "edited … but it is uncommitted" and leaves the committed module out of `written`, which skips its board refresh.
- **Assessment:** stopping may be right for a takeover or refusal, as the review proposed. The two sentences should then say "a recorded failed push" rather than any failed push.

**2. MEDIUM: F5, refusing every quoted top-level scalar makes some values unspellable, and the way forward does not work**
- **Changed text:**
  - The `parsePresetSetting` refusal, "want it unquoted".
  - The `docs/languages.md` sentence "A scalar value is spelled unquoted … and the table refuses a quoted one".
- **Case:** `key: ""`, which sets a string key to empty. `scalarSetTag` handles `value == ""`. Unquoted, it becomes `key:`, which is `!!null` and refused as "holds no value".
- **Same problem:** a dotted string key such as `build.command` whose value starts with `{` or `[`, or holds `: `, cannot be written as a plain scalar either.
- **Premise left open:** a block scalar (`key: |-` then `null`) passes the new style check and still reaches the config set as bare `null`.
- **No shipped preset is affected.**
- **A narrower rule:** refuse a quoted, literal or folded scalar only when its bare text would be read as something other than that string, for example when it resolves to null, bool or number. Alternatively, keep the rule and have the message and doc name the cases it cannot express.

**No finding**
- **F1:** `gate.tiers.<tier>.all_targets` matches the form in the gate template. "Directories" is accurate for the pytest and vitest presets.
- **F4:** the intro now agrees with the preset and with the TypeScript guide.

No throwaway repositories created.

Tool calls:
- One Bash call read `Bolt.PushRecorded` in `internal/fabricengine/bolt.go` and the `all_targets` lines in `internal/gateslot/template.yaml`. My context had neither the push method's body nor the key's definition.
