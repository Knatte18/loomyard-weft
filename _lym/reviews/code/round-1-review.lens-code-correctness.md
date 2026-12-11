```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes.

**Functions and branches run**

- `langtable.parsePreset`
  - Absent node (Kind 0) → nil: correct.
  - Sequence `[gate]` → "no mapping" refusal: correct.
  - `{gate: {}}` → "holds no mapping of keys": correct.
  - Module named twice: yaml.v3 keeps duplicate keys in a Node, so the loop reaches "twice". Correct; the test row reaches it.
  - Empty module name `"": {a: 1}` → refusal: correct.
- `langtable.parsePresetSetting`
  - Scalar `scoper: python` → "python": correct.
  - Bool `deny_python: false` → "false", which a `!!bool` leaf keeps: correct.
  - Null `a:` → refusal: correct.
  - Top-level alias `*x` → refusal: correct.
  - Nested mapping with a comment → `toFlow` and Marshal give flow YAML that `openMapEntryNode`/`replaceSequence` parse back. Correct; `TestApplyPreset` pins the build and tier0 commands exactly.
  - Top-level quoted scalar `a: "5"` or `a: "null"` → passed as bare `5` or `null`, while the same scalar nested in a mapping keeps its quotes. Inconsistent: finding 2.
  - Anchored node referenced by an alias nested inside a mapping → renders `*x` with no anchor. The parse accepts it, and the write later refuses it. Finding 3.
- `toFlow`: a mapping holding a list holding a mapping → all set to flow, comments cleared: correct.
- `PresetModule.Keys` with empty Settings → empty slice. This cannot happen because parse refuses an empty module: correct.
- `hubWrite.failure`
  - writeErr set → "…; path unchanged", same text as before.
  - commitErr only → "edited … uncommitted", same text as before.
  - Both nil → "".
  - Both set → writeErr wins, as before.
  - Correct as a refactor; finding 1 covers how the preset uses it.
- `reportHubWrite`: preserved nil → no field; preserved non-empty → field; notice kept. Matches the old `extra` map for both `setHubWide` and `editHubWide` (nil before). Correct.
- `writeHubWide`: the body is unchanged. The layer event is recorded only when the snapshot succeeded and writeErr is nil, as before. Correct.
- `setHubWide`/`editHubWide`: same envelopes and exit codes as before: correct.
- `applyPreset`
  - language "go" (row, no preset) → refusal: correct.
  - "" or "rust" (no row) → zero Row, nil Preset → refusal: correct.
  - board "" → refusal before the guard: correct.
  - Guard error or guard refusal → refused before any write: correct.
  - Unknown module → panic before any write: correct.
  - Loader refusal on module 2 → stops, `written` = [module 1], the file restored by rollback: correct.
  - Commit succeeds and push fails → wrong result: finding 1.
- `runPreset`
  - `resolveReal` error → Err: correct.
  - Partial failure → refresh runs for each committed module: correct.
  - Keys `tiers.tier0` → top-level `tiers` in `touchesBoardSetting`: correct.
- `presetLanguages` on the shipped table → [python, typescript] in file order: correct.
- `moduleNames(nil)` → `[]`, which marshals as JSON `[]`: correct.

**Findings**

1. **MEDIUM · design** — `internal/configcli/preset.go:112` (`applyPreset`). A failed push stops the preset and misreports a committed module.
   - Evidence: `newHubCommit` (`internal/configcli/hubwide.go:179-184`) returns `bolt.Push`'s error after `CommitWritten` has already committed. `Bolt.PushRecorded` (`internal/fabricengine/bolt.go:147`) returns a `*PushFailedError` on a failed push.
   - What happens: `writeHubWide` sets `commitErr`, and `failure()` reports "edited &lt;path&gt; but it is uncommitted … the next board sync commits it" although the file is committed. `applyPreset` leaves the module out of `written`, stops before the remaining modules, and `runPreset` skips the board refresh for it.
   - Consequence: on a hub whose push keeps failing (offline, or origin unreachable), every rerun writes and commits `gate` again, fails its push again and stops there. The lenses, language and shuttle modules are never written. A single `lym config &lt;module&gt; --set` in the same state leaves its write standing.
   - Stale docs: `doc.go:177` ("stays uncommitted") and the way forward in the refusal ("correct what the error names, then run … again") are wrong for this case.
   - Fix: treat a module committed with only its push failed as written. Collect the push failure as a notice, or stop with a text that names the commit as made and the push as owed.
2. **LOW · design** — `internal/langtable/preset.go:886` (`parsePresetSetting`). A top-level scalar loses its YAML quoting, while a nested one keeps it.
   - Example: `key: "null"` reaches `scalarSetTag` (`internal/yamlengine/set.go:325-327`) as the bare text `null` and is written as a null. On a shaped or open-map key, `"5"` becomes an int. The same value inside a mapping stays a string.
   - The table author writes YAML, so the quoting they wrote is silently undone. No shipped preset holds such a value.
   - Fix: refuse a quoted top-level scalar whose bare text resolves to a non-string tag, or render it with its quoting kept.
3. **NIT · design** — `internal/langtable/preset.go:887-893`. An alias nested inside a mapping or list value passes the parse.
   - `yaml.Marshal` emits `*name` with no anchor, so `openMapEntryNode`/`replaceSequence` refuse it at write time (`internal/yamlengine/set.go:387`), after earlier modules have been committed.
   - The parse refuses only a top-level alias. A shipped preset with one would fail `TestApplyPreset`, which bounds the impact.

**Tool calls**

- Read `newHubCommit` and `output.ErrFields` (`internal/configcli/hubwide.go:169-188`, `internal/output/output.go:34-43`): the manifest held the `hubCommitFunc` type but not the real commit's push behaviour or the ErrFields envelope.
- Read `Bolt.Push`/`PushRecorded` (`internal/fabricengine/bolt.go:126-155`): to confirm that a failed push after a commit returns an error to the commit function.

I created no throwaway repository.
