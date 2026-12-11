---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The notice does not say the push is owed to the next board sync, as proposed: it says the config is committed but not pushed and carries the push error, whose own way forward depends on the failure's class (internal/fabricengine/pushclassified.go, PushFailedError.Error), so one fixed promise would be wrong for some classes."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- F1: `internal/configcli/preset.go`'s help text names no config key, and `docs/languages.md` writes `gate.tiers.<tier>.all_targets`.
- F2: `applyPreset` counts a module whose commit landed and whose push returned a `*fabricengine.PushFailedError` as written, goes on, and carries each such error in a `notice` field.
  A later refusal's envelope carries the notice too.
  `internal/configcli/doc.go` and the doc comment say so.
- F4: `docs/python-hub.md`'s intro lists `lenses.yaml`.
- F5: `parsePresetSetting` refuses a quoted top-level scalar, naming a `|-` block scalar for a text YAML cannot hold unquoted.
  `docs/languages.md` states the rule.

Red-checked in tier 0, each with its code disabled and then restored:

- `TestApplyPreset/a_failed_push_after_a_commit_does_not_stop_the_preset` failed: exit code 1 for 0, one commit for two, an empty `written` and no notice.
- `TestParse_RefusesAMalformedTable/APresetScalarInQuotes` failed: `Parse()` returned no error.

`lym gate test ./internal/configcli ./internal/langtable` passed after the self-check's changes.

Gate repair: the verify gate failed `TestEnforcement_BoltDirNameDeclaredOnce`, because the new F2 test row spelled the Bolt directory name literally.
The row in `internal/configcli/preset_test.go` now builds it from `fabriclayout.BoltDirName`; the expected text is the same.
`lym gate test ./internal/lymcwd ./internal/configcli` passed, and its log shows that test ran and passed.

## Self-check

- fix-code-correctness, LOW, some values cannot be spelled unquoted: fixed-differently. The rule stays, and the refusal and `docs/languages.md` name the block scalar.
- fix-code-consistency, MEDIUM, `docs/languages.md` read as covering scalars inside a mapping or list: fixed.
- fix-code-consistency, LOW, "a failed push" overstates what goes on: fixed, both sentences say a recorded failed push.
- fix-proposal, MEDIUM, the same overstatement: merged with the line above.
- fix-proposal, MEDIUM, quoted-scalar refusal leaves values unspellable: fixed-differently, merged with the correctness line.
  The narrower rule was not taken: it would add a second reading of YAML types to the parser, and the block scalar already spells every such value.
  A block scalar holding `null` or a number is still read as its bare text; no shipped preset holds one.

## Disputed

None.

## Deferred

None.

## Rulings

None.
